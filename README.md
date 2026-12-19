# Infrastructure Automation

Use Ansible to prepare an Ubuntu server, harden SSH, and install Docker and NGINX.
Run commands from the repository root. [ansible.cfg](ansible.cfg) selects the
[development inventory](inventories/development/host.yml) by default. Its
`dev` group contains one host, `dev-server`.

## Configure development access

On the control machine, install Ansible with the `ansible.builtin.deb822_repository`
module, an SSH client, and direnv with its shell hook enabled. The server needs
Python 3 and a non-root account with sudo privileges and your public key installed.

Create a local `.env` file (ignored by Git). Replace the example values and set
`DEV_PORT` to the server's **current** SSH port.

```dotenv
DEV_HOST_IP=192.0.2.10
DEV_SSH_USER=deploy
DEV_SSH_KEY=/home/me/.ssh/id_ed25519
DEV_PORT=22
```

Run `direnv allow` to load the file through [.envrc](.envrc). If the key has a
passphrase, load it with `ssh-add "$DEV_SSH_KEY"`.

Ansible checks SSH host keys. Verify the host fingerprint on first connection
and confirm that key-based login works before applying hardening.

```bash
ssh -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no \
  -i "$DEV_SSH_KEY" -p "$DEV_PORT" "$DEV_SSH_USER@$DEV_HOST_IP"
```

Keep that session open. In another local terminal in the repository, check the
target, connectivity, and playbook syntax.

```bash
ansible-inventory --graph
ansible dev -m ping
ansible-playbook playbooks/provision.yml --syntax-check
```

## First run

[provision.yml](playbooks/provision.yml) runs these plays in order. Each targets
all hosts in the selected inventory and uses sudo. Omit `-K` for passwordless sudo.

| Playbook | Changes |
| --- | --- |
| [prepare.yml](playbooks/prepare.yml) | Installs common tools, CA certificates, python3-debian, Certbot, and its NGINX plugin. |
| [hardening.yml](playbooks/hardening.yml) | Installs and validates an SSH configuration drop-in, reloads SSH on change, and purges packages listed in `hardening_unwanted_pkgs`. |
| [docker.yml](playbooks/docker.yml) | Adds Docker's APT repository, installs Docker Engine, containerd, Buildx, and Compose, enables and starts Docker, and adds the SSH user to the docker group. |
| [nginx.yml](playbooks/nginx.yml) | Adds the nginx.org APT repository and installs NGINX. Site configuration and certificate issuance are separate steps. |

**Before hardening**, allow TCP port 2222 through any applicable firewalls.
Review the [SSH settings](playbooks/files/sshd-hardening.conf) and
[package removal list](inventories/development/group_vars/all.yml).
The SSH drop-in sets port 2222 and disables root login, password authentication,
and forwarding.

Run the first two plays separately so you can update the connection port before
Ansible reconnects.

```bash
ansible-playbook playbooks/prepare.yml -K
ansible-playbook playbooks/hardening.yml -K
```

Set `DEV_PORT=2222` in `.env` and run `direnv reload`. Repeat the SSH command
above in a new terminal and verify the host fingerprint for the new port.
Keep the original session open until the new login succeeds. Then continue locally.

```bash
ansible dev -m ping
ansible-playbook playbooks/docker.yml -K
ansible-playbook playbooks/nginx.yml -K
```

## Subsequent runs

Once SSH is reachable on port 2222 and `DEV_PORT` matches, run all four plays together.

```bash
ansible-playbook playbooks/provision.yml -K
```

Log in to the server again to pick up Docker group membership, then verify the installation.

```bash
docker version
docker compose version
nginx -v
```

## Production status

The [production inventory](inventories/production/host.yml) is empty.
Before provisioning production, define the hosts and connection settings and
rename `hardening_unwanted_packages` in the [production variables](inventories/production/group_vars/all.yml)
to `hardening_unwanted_pkgs`, which the hardening play expects.
Select production explicitly with `-i inventories/production/host.yml`.

## License

See the [GNU General Public License v3](LICENSE).
