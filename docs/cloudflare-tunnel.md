# Cloudflare Tunnel

Sites on a tunnel host are reached only through a Cloudflare Tunnel. cloudflared runs on the host, keeps outbound connections to Cloudflare, and hands each request to the local nginx. Ports 80 and 443 are closed in UFW (`platform_ufw_allow_web: false`), so nothing on the internet can reach nginx directly, and a site that isn't in the tunnel is unreachable.

nginx serves a Cloudflare Origin CA certificate for each site. Only Cloudflare trusts those, which is fine because only Cloudflare connects, and they last 15 years, so nothing needs renewing. Set the zone's SSL mode to Full (strict).

The `cloudflared` role in `bootstrap-server.yml` manages the package, the tunnel config, the systemd unit, the Origin CA root and the heartbeat. Two things never leave the host and are never in this repo, the tunnel secret (`/etc/cloudflared/<tunnel id>.json`) and the certificate keys. The role only checks that they exist and match.

Each host's own values go in the gitignored `ansible/inventory/host_vars/<host>.yml`. See [host_vars/example.yml](../ansible/inventory/host_vars/example.yml).

## Add a site to a tunnel host

1. Make a key and a certificate request on the host, so the key stays there.

   ```bash
   d=/etc/ssl/cloudflare-origin
   sudo openssl req -new -newkey rsa:2048 -nodes -subj "/CN=example.com" \
     -keyout $d/example.com.key -out $d/example.com.csr
   sudo chmod 600 $d/example.com.key
   ```

2. In the Cloudflare dashboard, open the zone, then SSL/TLS, Origin Server, Create Certificate. Choose "Use my private key and CSR", paste the CSR, and keep `example.com` and `*.example.com`. Save the certificate as `/etc/ssl/cloudflare-origin/example.com.pem`.
3. Point the site's nginx vhost at `/etc/ssl/cloudflare-origin/example.com.pem` and `.key`, then run `nginx -t` and reload.
4. Add the hostnames to `platform_cloudflared_hostnames` and the certificate name to `platform_cloudflared_origin_certs` in the host's host_vars, and run the role.

   ```bash
   ansible-playbook playbooks/bootstrap-server.yml -l <host> --tags cloudflared --check --diff
   ansible-playbook playbooks/bootstrap-server.yml -l <host> --tags cloudflared
   ```

5. In the zone's DNS, make each hostname a proxied CNAME to `<tunnel id>.cfargotunnel.com`, and set SSL/TLS to Full (strict).

## Set up a new tunnel host

1. Create a locally managed tunnel. Either run `cloudflared tunnel login` and `cloudflared tunnel create <name>` on the host, or create it through the Cloudflare API with your own secret and write the credentials file yourself. Either way the file ends up as `/etc/cloudflared/<tunnel id>.json`, mode 600.
2. Create a Better Stack heartbeat (period 60 s, grace 120 s) and copy its URL.
3. Fill in the host's host_vars, set `platform_cloudflared_enabled: true` for its group, and run the role. Then add the sites as above.
4. Once every site answers through the tunnel, set `platform_ufw_allow_web: false` and run `--tags ufw`.

## Alert when a tunnel goes down

A systemd timer (`cloudflared-heartbeat.timer`) runs every minute. It asks cloudflared's `/ready` endpoint whether the tunnel has a live connection, and pings the Better Stack heartbeat only if it does. If cloudflared stops, loses Cloudflare, or the host goes down, the pings stop and Better Stack opens an incident after about three minutes.

## Roll back a site

Origin certificates only work behind Cloudflare, so leaving the tunnel needs a publicly trusted certificate again.

1. Set `platform_ufw_allow_web: true` and run `--tags ufw`.
2. Run certbot for the site and point its vhost back at the Let's Encrypt certificate.
3. Change the DNS record back to a proxied A record with the host's IP.
4. Remove the hostname from the host_vars and run the role.
