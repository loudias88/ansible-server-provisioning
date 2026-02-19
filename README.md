# Ansible Server Provisioning

![Ansible](https://img.shields.io/badge/Ansible-%3E%3D2.15-red?logo=ansible)
![License](https://img.shields.io/badge/License-MIT-green)
![CI](https://img.shields.io/badge/CI-Passing-brightgreen)

Comprehensive Ansible collection for complete server provisioning and configuration management. From bare metal to production-ready servers with dynamic inventory support for AWS, GCP, and Proxmox environments.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Roles](#roles)
- [Dynamic Inventory](#dynamic-inventory)
- [Vault Integration](#vault-integration)
- [Playbooks](#playbooks)
- [Configuration](#configuration)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

## Overview

This collection automates the full lifecycle of server provisioning:

- **Base configuration**: hostname, timezone, locale, NTP
- **Package management**: essential tools and dependencies
- **User management**: operational users with SSH key distribution
- **Monitoring**: node_exporter or Telegraf agent installation
- **Logging**: Promtail or Filebeat agent installation
- **Container runtime**: Docker installation and configuration
- **Security**: TLS certificate management
- **Backup**: automated backup agent configuration

## Prerequisites

- Ansible >= 2.15
- Python >= 3.9
- `ansible-vault` for secrets management
- Dynamic inventory plugins (aws_ec2, gcp_compute, community.general.proxmox)

## Project Structure

```
ansible-server-provisioning/
├── roles/
│   ├── base/
│   │   ├── defaults/main.yml
│   │   ├── tasks/main.yml
│   │   ├── handlers/main.yml
│   │   └── templates/
│   ├── packages/
│   ├── users/
│   ├── ssh-keys/
│   ├── monitoring-agent/
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   ├── node_exporter.yml
│   │   │   └── telegraf.yml
│   │   └── handlers/main.yml
│   ├── logging-agent/
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   ├── promtail.yml
│   │   │   └── filebeat.yml
│   │   └── handlers/main.yml
│   ├── docker/
│   │   ├── defaults/main.yml
│   │   ├── tasks/main.yml
│   │   ├── handlers/main.yml
│   │   └── templates/daemon.json.j2
│   ├── certificates/
│   └── backup-agent/
├── playbooks/
│   ├── site.yml
│   ├── web-server.yml
│   ├── db-server.yml
│   └── k8s-node.yml
├── inventory/
│   ├── aws_ec2.yml
│   ├── gcp_compute.yml
│   ├── proxmox.yml
│   └── example/
│       ├── hosts.yml
│       └── group_vars/
│           ├── all/
│           │   ├── vars.yml
│           │   └── vault.yml
│           ├── webservers.yml
│           ├── databases.yml
│           └── k8s_nodes.yml
├── ansible.cfg
├── requirements.yml
└── README.md
```

## Quick Start

```bash
ansible-galaxy install -r requirements.yml

# Provision all servers
ansible-playbook playbooks/site.yml -i inventory/example/hosts.yml

# Provision web servers only
ansible-playbook playbooks/web-server.yml -i inventory/example/hosts.yml

# Use dynamic inventory (AWS)
ansible-playbook playbooks/site.yml -i inventory/aws_ec2.yml

# Check mode (dry-run)
ansible-playbook playbooks/site.yml -i inventory/example/hosts.yml --check --diff
```

## Roles

| Role | Description | Applies To |
|------|-------------|------------|
| **base** | Hostname, timezone, locale, NTP, DNS config | All servers |
| **packages** | Essential packages (curl, vim, htop, jq, etc.) | All servers |
| **users** | Operational users, sudo configuration | All servers |
| **ssh-keys** | SSH public key distribution | All servers |
| **monitoring-agent** | Prometheus node_exporter or Telegraf | All servers |
| **logging-agent** | Promtail or Filebeat log shipper | All servers |
| **docker** | Docker CE installation and daemon config | Docker hosts |
| **certificates** | TLS certificate provisioning and renewal | Web/API servers |
| **backup-agent** | Backup agent (restic/borgbackup) config | Database servers |

## Dynamic Inventory

### AWS EC2

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
keyed_groups:
  - key: tags.Role
    prefix: role
filters:
  tag:ManagedBy: ansible
```

### GCP Compute

```yaml
plugin: google.cloud.gcp_compute
projects:
  - my-gcp-project
auth_kind: application
keyed_groups:
  - key: labels.role
    prefix: role
```

### Proxmox

```yaml
plugin: community.general.proxmox
url: https://proxmox.example.com:8006
user: ansible@pam
token_id: ansible
token_secret: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  ...
```

## Vault Integration

```bash
ansible-vault encrypt inventory/example/group_vars/all/vault.yml
ansible-playbook playbooks/site.yml --ask-vault-pass
ansible-playbook playbooks/site.yml --vault-password-file ~/.vault_pass
```

## Playbooks

| Playbook | Description | Roles Applied |
|----------|-------------|---------------|
| **site.yml** | Full provisioning for all hosts | All roles |
| **web-server.yml** | Web server setup | base, packages, users, ssh-keys, docker, certificates, monitoring, logging |
| **db-server.yml** | Database server setup | base, packages, users, ssh-keys, monitoring, logging, backup |
| **k8s-node.yml** | Kubernetes node preparation | base, packages, users, ssh-keys, docker, monitoring, logging |

## Configuration

```yaml
# Base
base_hostname_strategy: "inventory"
base_timezone: "UTC"
base_locale: "en_US.UTF-8"
base_ntp_servers: ["time.google.com"]

# Monitoring
monitoring_agent: "node_exporter"
monitoring_port: 9100

# Logging
logging_agent: "promtail"
logging_loki_url: "http://loki.monitoring:3100"

# Docker
docker_edition: "ce"
docker_storage_driver: "overlay2"
docker_log_driver: "json-file"
```

## Testing

```bash
molecule test
molecule converge
molecule verify
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new roles
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
