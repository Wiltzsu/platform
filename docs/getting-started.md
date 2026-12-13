# Getting started

**Recommended path:** Bootstrap a VPS → provision a **Bedrock** site with `site-bedrock.yml` → wire `reusable-deploy-bedrock.yml` (full path below). **Laravel** apps use the reusable deploy workflow; nginx vhost is manual until `site-nginx.yml` is implemented.

## Prerequisites

- Ansible 2.14+ on your laptop
- SSH access to the target server (root on a fresh VPS, or sudo user)
- Python 3 on the target (Ubuntu images include it)

```bash
# Ubuntu/Debian
sudo apt install ansible

# Or pip
pip install ansible

# Ansible collection for UFW module
cd ansible
ansible-galaxy collection install -r requirements.yml
```

## First bootstrap

1. Copy example config files:

   ```bash
   cp ansible/inventory/hosts.example.yml ansible/inventory/hosts.yml
   cp ansible/inventory/group_vars/all.example.yml ansible/inventory/group_vars/all.yml
   ```

2. Set variables in `inventory/group_vars/all.yml`:
   - `platform_admin_user` — sudo user that will SSH in (must already exist on first run if not using root-only bootstrap)
   - `platform_ssh_allowed_users` — usernames allowed in `sshd_config`
   - `platform_ufw_allow_web` — open 80/443 if this server serves HTTP(S) directly. Set it to false for a host whose sites are reached only through a Cloudflare Tunnel, and the role removes the rules.

3. Run the playbook:

   ```bash
   cd ansible
   ansible-playbook -i inventory/hosts.yml playbooks/bootstrap-server.yml
   ```

4. Test SSH in a **new terminal** before closing your current session.

## Ubuntu Pro (optional)

Ubuntu Pro adds security fixes for universe packages (esm-apps) that plain Ubuntu doesn't get. The free personal token covers 5 machines, so the `unattended_upgrades` role attaches it only for groups that set `unattended_upgrades_ubuntu_pro_attach: true` (see `inventory/group_vars/apps.yml`). Once attached, unattended-upgrades installs the ESM fixes automatically.

1. Copy the token from <https://ubuntu.com/pro/dashboard>.
2. Add it to `inventory/group_vars/all.yml` as an encrypted value. `ansible-vault` asks for a new vault password; then paste the token and press Ctrl-D twice:

   ```bash
   cd ansible
   ansible-vault encrypt_string --ask-vault-pass --stdin-name vault_ubuntu_pro_token >> inventory/group_vars/all.yml
   ```

   Don't use a separate `group_vars/all/` directory for it: when that directory exists, Ansible stops reading `all.yml`.

3. Attach (dry run first):

   ```bash
   ansible-playbook playbooks/bootstrap-server.yml -l apps,monitoring --tags unattended_upgrades --ask-vault-pass --check
   ansible-playbook playbooks/bootstrap-server.yml -l apps,monitoring --tags unattended_upgrades --ask-vault-pass
   ```

4. Check on a host: `pro status` should list esm-apps and esm-infra as enabled.

The token is only decrypted on a run that attaches, so other playbook runs don't need `--ask-vault-pass`.

## Creating the admin user (before bootstrap)

On a brand-new VPS, create your admin user first (from `linux-server-utils` or manually), copy your SSH key to your laptop, then run bootstrap with that user in `platform_ssh_allowed_users`.

Order matters:

1. Create sudo user + SSH keys
2. Verify login works
3. Run `bootstrap-server.yml` (disables root SSH, enables firewall, etc.)

## Adding a new site

### Laravel (manual nginx for now)

1. Prepare the app directory (see [setup-app-directory.sh](https://github.com/Wiltzsu/linux-server-utils/blob/master/web/setup-app-directory.sh)):

   ```bash
   sudo /usr/local/src/linux-server-utils/web/setup-app-directory.sh /var/www/myapp william
   ```

2. Copy `templates/nginx-site.conf.j2` to `/etc/nginx/sites-available/myapp.conf`
3. `sudo ln -s ... sites-enabled/` and `sudo certbot --nginx -d myapp.example.com`
4. Add the fail2ban guard to the redirect blocks Certbot just wrote (see [After Certbot](#after-certbot-guard-the-redirect-blocks))
5. Wire app repo to `reusable-deploy-laravel.yml` or add a custom workflow
6. Add [GitHub Actions deploy key secrets](#set-up-a-github-actions-deploy-key) to the app repo

An Ansible `site-nginx` playbook is on the roadmap.

### Bedrock WordPress (Ansible + reusable deploy)

1. Copy and edit Bedrock vars:

   ```bash
   cp ansible/inventory/group_vars/site_bedrock.example.yml ansible/inventory/group_vars/site_bedrock.yml
   # bedrock_domain: example.com
   # bedrock_deploy_path: /var/www/example  (must match deploy.yml deploy_path)
   ```

2. Provision the shell:

   ```bash
   cd ansible
   ansible-playbook -i inventory/hosts.yml playbooks/site-bedrock.yml -K
   ```

3. Add `deploy.yml` in the Bedrock repo:

   ```yaml
   jobs:
     deploy:
       uses: Wiltzsu/platform/.github/workflows/reusable-deploy-bedrock.yml@master
       with:
         deploy_path: /var/www/example   # must match bedrock_deploy_path
         theme_path: web/app/themes/example-theme
       secrets:
         SSH_KEY: ${{ secrets.SSH_KEY }}
         HOST: ${{ secrets.HOST }}
         USER: ${{ secrets.USER }}
   ```

4. After first deploy + DB import: `wp search-replace` with `--path=web/wp`, then `sudo certbot --nginx -d example.com -d www.example.com`, then [guard the redirect blocks](#after-certbot-guard-the-redirect-blocks).

`bedrock_domain` must match the domain you registered. The folder name on disk (e.g. `/var/www/example`) can differ — optional symlink for nginx: `ln -s /var/www/example /var/www/example.com`.

### After Certbot: guard the redirect blocks

fail2ban bans IPs with an http-level `deny`, but nginx runs `return` (rewrite phase) before `deny` (access phase). A server block that only redirects (Certbot's port-80 block, a `www` → apex block) would answer banned IPs with the redirect. Make this the first line inside every such block.

```nginx
server {
    include snippets/f2b-guard.conf;
    if ($host = example.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot
    ...
}
```

The snippet comes from the `fail2ban` role and returns 403 to banned IPs. Then run `sudo nginx -t && sudo systemctl reload nginx`. Blocks that serve the site don't need it, because `deny` already covers them.

## GitHub Actions secrets (per app repo)

| Secret | Description |
|--------|-------------|
| `SSH_KEY` | Private deploy key (no passphrase) — see below |
| `HOST` | Server IP or hostname (origin server, not CDN) |
| `USER` | SSH username (same user for every app on that server) |

Use the **same** `HOST`, `USER`, and `SSH_KEY` in every app repo that deploys to the same VPS. Each app workflow only differs by `deploy_path`.

## Set up a GitHub Actions deploy key

This is separate from the passphrase-protected key created by [`create-user.sh`](https://github.com/Wiltzsu/linux-server-utils/blob/master/user/create-user.sh) for laptop login. GitHub Actions cannot enter a key passphrase, so CI needs its own key.

### 1. On the server

SSH in as your deploy user (or root) and run:

```bash
sudo /usr/local/src/linux-server-utils/user/setup-github-deploy-key.sh william
```

Or, if you are already logged in as `william`:

```bash
~/path/to/linux-server-utils/user/setup-github-deploy-key.sh
```

The script creates `~/.ssh/github_actions_deploy`, appends the public key to `authorized_keys`, and prints the private key path.

### 2. In GitHub (per app repo)

Open **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
|--------|--------|
| `USER` | SSH username (e.g. `william`) |
| `HOST` | Server IP |
| `SSH_KEY` | Full private key from `cat ~/.ssh/github_actions_deploy` |

Include the `-----BEGIN OPENSSH PRIVATE KEY-----` / `-----END ...-----` lines. Do not commit this key to git.

### 3. Verify before the first deploy

From your laptop (after saving the private key locally):

```bash
chmod 600 ~/.ssh/github_actions_deploy
ssh -i ~/.ssh/github_actions_deploy -o IdentitiesOnly=yes william@YOUR_SERVER_IP "echo SSH OK"
```

You should see `SSH OK`. Then push to `master` (or re-run the deploy workflow).

### Checklist when changing SSH access

If you disable root login or rename the deploy user, update all of the following:

1. `AllowUsers` in `/etc/ssh/sshd_config` includes the deploy user
2. GitHub secret `USER` matches that username
3. The deploy public key is still in that user's `authorized_keys`
4. App directories are owned by `user:www-data` (see `setup-app-directory.sh`)

### One key, many apps

SSH authenticates the **user**, not the site. One deploy key on the server can deploy to `/var/www/app-one`, `/var/www/app-two`, and so on — each app workflow sets its own `deploy_path`. Use separate keys per app only if you want tighter isolation when a repo secret leaks.
