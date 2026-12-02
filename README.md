# 🧰 doctl — DigitalOcean from the Terminal

**doctl** is the official DigitalOcean command-line tool. Almost everything you click in
[cloud.digitalocean.com](https://cloud.digitalocean.com) — Droplets, apps, databases, DNS, firewalls, Kubernetes —
you can do with one command, in a script, in CI or from cron.

*Written December 2026 for **doctl v2.12**. Commands checked against the official doctl reference.*

Related guides:
* 🌊 [gde-digitalocean-info](https://github.com/zimindev/gde-digitalocean-info) — all DigitalOcean services and prices
* 💧 [gde-digitalocean-droplet](https://github.com/zimindev/gde-digitalocean-droplet) — your own Linux server
* 🎯 [gde-digitalocean-app](https://github.com/zimindev/gde-digitalocean-app) — App Platform

---

## 📥 Step 1: Install

| System | Command |
| --- | --- |
| **Arch Linux** | `sudo pacman -S doctl` |
| **Ubuntu** (Snap) | `sudo snap install doctl` |
| **macOS** | `brew install doctl` |
| **Any Linux** | download `doctl-<version>-linux-amd64.tar.gz` from [GitHub releases](https://github.com/digitalocean/doctl/releases), `tar xf` it, move `doctl` to `/usr/local/bin` |
| **Windows** | download `doctl-<version>-windows-amd64.zip` from GitHub releases, unpack, add the folder to `PATH` |

```bash
doctl version
```

**Snap only** — give doctl access to what it needs:

```bash
sudo snap connect doctl:ssh-keys :ssh-keys   # doctl compute ssh
sudo snap connect doctl:kube-config          # kubeconfig for Kubernetes
sudo snap connect doctl:dot-docker           # doctl registry login
```

---

## 🔑 Step 2: Log in (API token)

1. Control panel → **API** → **Tokens** → **Generate New Token**.
2. Name it, set an expiry and scopes (full access or only what you need) → **Generate Token**.
3. Copy it — it is shown **only once**.

```bash
doctl auth init                 # paste the token when asked
doctl account get               # check: shows your email and status
```

⚠️ The token = full access to your account. Never commit it, never paste it into chats or tickets.
If it leaks — delete it in **API → Tokens** right away.

### Several accounts / teams (contexts)

```bash
doctl auth init --context work          # save a second token under the name "work"
doctl auth list                         # all contexts, (current) marks the active one
doctl auth switch --context work        # switch
doctl auth switch --context default     # back
doctl auth remove --context work        # forget the token

doctl compute droplet list --context work   # one command in another context
```

In CI use an environment variable instead of `auth init`:

```bash
export DIGITALOCEAN_ACCESS_TOKEN=dop_v1_...
doctl compute droplet list
```

---

## ⚙️ Output: tables, columns, JSON

```bash
doctl compute droplet list                                      # table
doctl compute droplet list --format Name,PublicIPv4,Status      # only these columns
doctl compute droplet list --format PublicIPv4 --no-header      # plain values for scripts
doctl compute droplet list -o json | jq '.[].name'              # JSON
```

Useful global flags:

| Flag | What |
| --- | --- |
| `-o json` / `--output json` | JSON instead of a table |
| `--context NAME` | use another saved account |
| `-t TOKEN` / `--access-token` | token for one command |
| `--show` | show secrets (DB passwords) instead of `***` |
| `-v` / `--trace` | debug output / full HTTP log |

`--format` and `--no-header` exist on most `list` / `get` commands.

---

## 💰 Account and billing

```bash
doctl account get                 # email, team, Droplet limit
doctl balance get                 # month-to-date usage and balance
doctl invoice list                # invoices
```

---

## 💧 Droplets

### Look around first

```bash
doctl compute region list --format Slug,Name,Available
doctl compute size list --format Slug,PriceMonthly
doctl compute image list-distribution --format Slug,Distribution,Name
doctl 1-click list --type droplet                     # Marketplace images (wordpress, docker…)
```

### SSH key

```bash
doctl compute ssh-key import my-laptop --public-key-file ~/.ssh/id_ed25519.pub
doctl compute ssh-key list                             # ID, Name, FingerPrint
```

### Create

```bash
doctl compute droplet create web-1 \
  --region fra1 \
  --size s-1vcpu-1gb \
  --image ubuntu-24-04-x64 \
  --ssh-keys <key-id-or-fingerprint> \
  --enable-monitoring \
  --enable-backups \
  --tag-names web \
  --user-data-file cloud-init.yaml \
  --wait
```

`--wait` returns when the Droplet is ready. Without `--ssh-keys` a root password is sent by email.
A ready `cloud-init.yaml` is in [gde-digitalocean-droplet](https://github.com/zimindev/gde-digitalocean-droplet).

### Use

```bash
doctl compute droplet list --format ID,Name,PublicIPv4,Status
doctl compute droplet get web-1
doctl compute ssh web-1                                # ssh as root
doctl compute ssh web-1 --ssh-user deploy              # as another user
doctl compute ssh web-1 --ssh-command "uptime; df -h"  # run one command
```

### Power, snapshot, resize, delete

`droplet-action` commands take the Droplet **ID** (see `droplet list`).

```bash
ID=$(doctl compute droplet list web-1 --format ID --no-header)

doctl compute droplet-action reboot    $ID --wait
doctl compute droplet-action power-off $ID --wait      # ⚠️ still billed while off
doctl compute droplet-action power-on  $ID --wait

doctl compute droplet-action snapshot  $ID --snapshot-name web-1-2026-12-02 --wait
doctl compute snapshot list --resource droplet

doctl compute droplet-action resize    $ID --size s-2vcpu-2gb --wait                # CPU/RAM only, reversible
doctl compute droplet-action resize    $ID --size s-2vcpu-2gb --resize-disk --wait  # ⚠️ disk too, can't go back

doctl compute droplet delete web-1                     # asks for confirmation
doctl compute droplet delete web-1 --force             # ⚠️ no question, no undo
```

### Extra disk and static IP

```bash
doctl compute volume create data-1 --region fra1 --size 100GiB --fs-type ext4
doctl compute volume-action attach <volume-id> $ID --wait

doctl compute reserved-ip create --droplet-id $ID      # static IP that can move between Droplets
```

---

## 🛡️ Cloud Firewall

```bash
doctl compute firewall create --name web \
  --inbound-rules "protocol:tcp,ports:22,address:0.0.0.0/0 protocol:tcp,ports:80,address:0.0.0.0/0 protocol:tcp,ports:443,address:0.0.0.0/0" \
  --outbound-rules "protocol:tcp,ports:all,address:0.0.0.0/0 protocol:udp,ports:all,address:0.0.0.0/0 protocol:icmp,address:0.0.0.0/0" \
  --tag-names web

doctl compute firewall list
```

Rules are space-separated inside one quoted string. Applying by **tag** means every new Droplet with the tag
`web` gets the firewall automatically. SSH only from your IP: `address:203.0.113.10/32`.

---

## 🌐 DNS (domains hosted on DigitalOcean)

At your registrar set nameservers `ns1/ns2/ns3.digitalocean.com`, then:

```bash
doctl compute domain create mywebsite.com --ip-address 203.0.113.10     # zone + A record for @
doctl compute domain records create mywebsite.com \
  --record-type A --record-name www --record-data 203.0.113.10 --record-ttl 3600
doctl compute domain records create mywebsite.com \
  --record-type MX --record-name @ --record-data mail.mywebsite.com. --record-priority 10
doctl compute domain records list mywebsite.com
```

---

## 🎯 App Platform

```bash
doctl apps spec validate app.yaml
doctl apps create --spec app.yaml --wait
doctl apps list
doctl apps update <app-id> --spec app.yaml
doctl apps create-deployment <app-id> --force-rebuild
doctl apps logs <app-id> <component> --type build
doctl apps logs <app-id> <component> --type run --follow
doctl apps spec get <app-id> > app.yaml          # export an app made in the panel
```

Spec examples: [gde-digitalocean-app](https://github.com/zimindev/gde-digitalocean-app).

---

## 🗄️ Managed Databases

```bash
doctl databases options engines                  # what is available
doctl databases create db-1 --engine pg --version 17 --size db-s-1vcpu-1gb --region fra1 --num-nodes 1 --wait
doctl databases list --format ID,Name,Engine,Status

doctl databases connection <db-id> --show        # host, port, user, password, URI
doctl databases connection <db-id> --private     # VPC address (from Droplets in the same region)

doctl databases db create   <db-id> shop
doctl databases user create <db-id> shop_user --show

doctl databases firewalls append <db-id> --rule tag:web       # only Droplets tagged "web"
doctl databases firewalls append <db-id> --rule ip_addr:203.0.113.10
```

`--engine`: `pg`, `mysql`, `valkey`, `mongodb`, `kafka`, `opensearch`. Check versions with `databases options versions`.

---

## ☸️ Kubernetes

```bash
doctl kubernetes options versions
doctl kubernetes options sizes

doctl kubernetes cluster create k8s-1 --region fra1 \
  --node-pool "name=pool-1;size=s-2vcpu-4gb;count=2;auto-scale=true;min-nodes=2;max-nodes=4"

doctl kubernetes cluster kubeconfig save k8s-1   # adds the cluster to ~/.kube/config
kubectl get nodes

doctl kubernetes cluster list
doctl kubernetes cluster delete k8s-1            # ⚠️ also deletes the node Droplets
```

---

## 📦 Container Registry

```bash
doctl registry create my-registry --region fra1 --subscription-tier basic
doctl registry login                             # docker login for registry.digitalocean.com
docker tag myapp registry.digitalocean.com/my-registry/myapp:1.0
docker push registry.digitalocean.com/my-registry/myapp:1.0
doctl registry repository list-v2
```

---

## 🪣 Spaces (S3)

doctl manages only **access keys** for Spaces:

```bash
doctl spaces keys create backup-key --grants "bucket=my-bucket;permission=readwrite"
```

Upload / download files with any S3 tool (`s3cmd`, `rclone`, `aws s3`) using endpoint
`https://<region>.digitaloceanspaces.com`.

---

## ⚖️ Load Balancer

```bash
doctl compute load-balancer create --name lb-web --region fra1 \
  --forwarding-rules "entry_protocol:http,entry_port:80,target_protocol:http,target_port:80" \
  --health-check "protocol:http,port:80,path:/" \
  --tag-name web --wait
```

---

## 📊 Monitoring

```bash
# e-mail when RAM > 90% for 5 minutes on Droplets tagged "web"
doctl monitoring alert create \
  --type v1/insights/droplet/memory_utilization_percent \
  --compare GreaterThan --value 90 --window 5m \
  --tags web --emails you@example.com \
  --description "RAM > 90%"

# website uptime check
doctl monitoring uptime create my-site --target https://mywebsite.com --type https --regions eu_west
```

---

## 📁 Projects

```bash
doctl projects list --format ID,Name,IsDefault
doctl projects resources assign <project-id> --resource=do:droplet:<droplet-id>
```

---

## 🤖 Script example: Droplet → wait → IP → ssh

```bash
#!/usr/bin/env bash
set -euo pipefail
NAME=${1:-test-1}
KEY=$(doctl compute ssh-key list --format ID --no-header | head -1)

doctl compute droplet create "$NAME" --region fra1 --size s-1vcpu-1gb \
  --image ubuntu-24-04-x64 --ssh-keys "$KEY" --tag-names test --wait >/dev/null

IP=$(doctl compute droplet get "$NAME" --format PublicIPv4 --no-header)
echo "$NAME is up: $IP"
sleep 20                                   # sshd needs a few seconds after boot
ssh -o StrictHostKeyChecking=accept-new root@"$IP" uptime

# cleanup:  doctl compute droplet delete "$NAME" --force
```

---

## 🧩 Tips

* `doctl <command> --help` — every command has examples; aliases save typing: `doctl compute d ls` = `droplet list`.
* Shell completion: `doctl completion bash` (or `zsh`, `fish`) — add it to your shell config.
* Use **tags** (`web`, `prod`) — firewalls, alerts, DB access and load balancers can all target a tag.
* For long-lived infrastructure consider **Terraform** (`digitalocean` provider); doctl is great for quick jobs and scripts.
* Delete test resources when done: Droplets, volumes, snapshots and reserved IPs not attached to anything still cost money.

---

## 📚 More info

* doctl docs: [docs.digitalocean.com/reference/doctl](https://docs.digitalocean.com/reference/doctl/)
* All commands: [reference/doctl/reference](https://docs.digitalocean.com/reference/doctl/reference/)
* Install: [how-to/install](https://docs.digitalocean.com/reference/doctl/how-to/install/)
* Source & releases: [github.com/digitalocean/doctl](https://github.com/digitalocean/doctl)
