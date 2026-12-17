# Infrastructure Automation

An Ansible-based infrastructure automation project for provisioning, configuring, and managing self-hosted Ubuntu servers across development and production environments.

## Project Structure

```text
.
├── ansible.cfg
├── .envrc
├── inventories/
│   ├── development/
│   │   ├── group_vars/
│   │   │   └── all.yml
│   │   └── host.yml
│   └── production/
│       └── host.yml
├── playbooks/
│   ├── caddy.yml
│   ├── docker.yml
│   ├── hardening.yml
│   └── site.yml
├── LICENSE
└── README.md
```

## Prerequisites

- Ansible
- direnv
- SSH client
- Ubuntu Server
- SSH key pair
- Remote user with sudo privileges

## Configuration

Create a `.env` file in the project root:

```dotenv
DEV_HOST_IP=your-server-ip
DEV_SSH_USER=your-username
DEV_SSH_KEY=/path/to/private/key
DEV_SSH_PORT=
```

Allow direnv to load the environment variables:

```bash
direnv allow
```

If your SSH private key is passphrase-protected, load it into your SSH agent:

```bash
ssh-add "$DEV_SSH_KEY"
```

## Usage

### Test Connectivity

```bash
ansible dev -m ping
```

### Validate Playbook Syntax

```bash
ansible-playbook playbooks/docker.yml --syntax-check
```

### Install Docker and Docker Compose

```bash
ansible-playbook playbooks/docker.yml -K
```

### Verify Installation

On the managed server:

```bash
docker --version
docker compose version
```

## Project Goals

The goal of this project is to build a reproducible, secure, and maintainable self-hosted infrastructure while developing practical experience with Ansible, Linux system administration, containerization, and infrastructure as code.

## License

See the [LICENSE](LICENSE) file for details.# infra-anisble
