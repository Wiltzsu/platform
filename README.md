### platform

Ansible playbooks, reusable GitHub Actions workflows and nginx templates I use to set up and deploy to my own Ubuntu servers (apps on one host, monitoring on another). It's a personal lab, not a shared framework or anyone's production setup. Day-to-day server scripts live in the companion repo [linux-server-utils](https://github.com/Wiltzsu/linux-server-utils).

New host or new site? Start with [docs/getting-started.md](docs/getting-started.md): bootstrap, deploy keys, Bedrock provisioning, first deploy.

### What's here

| Path | What it does |
| --- | --- |
| [ansible/playbooks/bootstrap-server.yml](ansible/playbooks/bootstrap-server.yml) | Sets up a fresh Ubuntu VPS with common packages, SSH hardening, UFW, unattended upgrades, Cloudflare real IP for nginx, a catch-all server for unknown hosts, cloudflared for sites served through a [Cloudflare Tunnel](docs/cloudflare-tunnel.md), and fail2ban with SSH, nginx probe, 4xx-flood and recidive jails. Bans for sites behind Cloudflare go into nginx instead of the firewall, because the firewall only sees Cloudflare's IPs. Each role is tagged, so one can be applied to a live host on its own. |
| [ansible/playbooks/site-deploy-user.yml](ansible/playbooks/site-deploy-user.yml) | Restricted `deploy` user for GitHub Actions deploys: no sudo, one `restrict`ed key per app repo, root-owned `authorized_keys`. See [docs/deploy-user.md](docs/deploy-user.md). |
| [ansible/playbooks/site-bedrock.yml](ansible/playbooks/site-bedrock.yml) | Bedrock WordPress site: nginx and PHP-FPM, MySQL database and user, site directories, first `.env` and the nginx vhost. |
| [ansible/playbooks/site-ops.yml](ansible/playbooks/site-ops.yml) | Puts linux-server-utils on a host: restricted `utils-sync` user and read-only GitHub key, the clone, local config from examples, and cron jobs from inventory. |
| [ansible/playbooks/site-k3s.yml](ansible/playbooks/site-k3s.yml) | k3s cluster with embedded etcd on the hosts in `k3s_servers`: install, join, rolling restarts and upgrades. See [k3s cluster](#k3s-cluster). |
| [ansible/playbooks/site-nginx.yml](ansible/playbooks/site-nginx.yml) | Placeholder for generic nginx-only sites; for now it just points to `site-bedrock.yml`. |
| [ansible/inventory](ansible/inventory) | Example inventory and group vars for the app + monitoring host split. |
| [.github/workflows](.github/workflows) | Reusable deploy workflows for Bedrock and Laravel, and the linux-server-utils sync ([docs/linux-server-utils-sync.md](docs/linux-server-utils-sync.md)). |
| [templates/nginx-site.conf.j2](templates/nginx-site.conf.j2) | nginx vhost template for Laravel apps, copied in by hand for now (see getting started). |
| [terraform/hetzner](terraform/hetzner/README.md) | Placeholder for provisioning Hetzner VPS hosts. Nothing to apply yet. |
| [docs](docs) | Getting started, deploy user, utils sync, [Cloudflare Tunnel](docs/cloudflare-tunnel.md), and [testing playbook changes](docs/testing-changes.md) on staging or a throwaway VPS. |

### k3s cluster

The [k3s role](ansible/roles/k3s) builds a highly available [k3s](https://k3s.io) cluster. The first host in the `k3s_servers` group starts it, and the others join as servers. Use three hosts: etcd needs a majority, so three servers survive losing one. So far it runs on local lab VMs.

1. Add the hosts to `k3s_servers` in `ansible/inventory/hosts.yml`, each with its own `platform_k3s_node_ip` (see [hosts.example.yml](ansible/inventory/hosts.example.yml)).
2. Generate a join token with `openssl rand -hex 32` and set it as `platform_k3s_token` in `ansible/inventory/group_vars/k3s_servers.yml`. The file is gitignored; keep the token out of git.
3. Run the playbook from `ansible/`. It finishes when every node is Ready:

   ```bash
   ansible-playbook -i inventory/hosts.yml playbooks/site-k3s.yml
   ```

4. The kubeconfig is saved on your machine, separate from `~/.kube/config`. It gives full admin access to the cluster.

   ```bash
   export KUBECONFIG=~/.kube/k3s.yaml
   kubectl get nodes
   ```

**Upgrade:** change `platform_k3s_version` in the [role defaults](ansible/roles/k3s/defaults/main.yml) and run the playbook again. Servers upgrade one at a time, so etcd keeps its majority. Expect short interruptions for requests going through the node being upgraded.

**Config changes:** edit the [config template](ansible/roles/k3s/templates/config.yaml.j2) and run the playbook. k3s restarts one node at a time.

**Firewall:** the role doesn't open or close any ports yet. The nodes must be able to reach each other, and the API port (6443) should not be open to the internet.

### Not done yet

Laravel nginx setup through Ansible is still manual, there is no Terraform yet, and the k3s role doesn't manage the firewall.

### License

MIT
