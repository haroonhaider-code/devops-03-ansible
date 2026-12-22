# 03 — Ansible Configuration Management

[← All 17 DevOps projects](https://github.com/haroonhaider-code/devops-projects)

Use Ansible to configure Linux web servers the same way every time:
install Nginx, deploy a static site, and restart the service only when
the configuration changes.

## Files

- `playbook.yml` — installs Nginx, deploys the site, enables the service.
- `inventory.ini` — example inventory (replace the hostnames/IPs).

## Prerequisites

- Ansible on your control machine
- One or more Ubuntu/Debian target hosts reachable over SSH with keys
- Sudo access on the targets

## Run it

```bash
# Check connectivity first
ansible -i inventory.ini webservers -m ping

# Apply the playbook
ansible-playbook -i inventory.ini playbook.yml
```

## What I learned

- Idempotency is the whole point: running the playbook twice should
  report no changes the second time.
- Handlers keep restarts minimal — Nginx reloads only when config or
  content actually changes.
- Keep the inventory in Git, but keep passwords/keys out of it; use SSH
  keys and Ansible Vault for secrets.

## About this project

This is a hands-on learning build by **Haroon Haider** (Network &
Infrastructure Engineer @ FAST NUCES), created by following the
[techntricks/mdevops-projects](https://github.com/techntricks/mdevops-projects)
project series, with my own starter code, notes, and configuration written
from scratch. It is one of 17 projects in the
[DevOps Projects index](https://github.com/haroonhaider-code/devops-projects).

Replace every placeholder (account IDs, image names, domains, key pairs,
hostnames) with your own lab values before running anything. No real
credentials are stored in this repository.

[Portfolio](https://haroonhaider.cv/) ·
[LinkedIn](https://www.linkedin.com/in/haroonhaider-it) ·
[GitHub](https://github.com/haroonhaider-code)
