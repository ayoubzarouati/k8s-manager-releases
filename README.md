# K8s Manager

**English** | [Français](README.fr.md)

A self-hosted platform that turns an Ubuntu/Debian VPS into a managed Kubernetes host,
with a web dashboard for the cluster, the server itself, applications, domains, SSL
certificates, registry credentials and container images.

It installs with one command, **no Node.js needed on the server**:

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash
```

This repository holds the **signed release files** (see *Releases*) and the user
documentation; the source code is private. Questions and bug reports: open an issue here.

(If Node.js is already there, `npm install -g @zarouati/k8s-manager && sudo env "PATH=$PATH" k8s-manager init` works too.)

---

## Contents

1. [What you get](#1-what-you-get)
2. [How it works](#2-how-it-works)
3. [Requirements](#3-requirements)
5. [Install on a VPS](#5-install-on-a-vps)
6. [First login](#6-first-login)
7. [Using the dashboard](#7-using-the-dashboard)
8. [Common workflows (step by step)](#8-common-workflows-step-by-step)
9. [CLI reference](#9-cli-reference)
10. [Day-to-day operations](#10-day-to-day-operations)
11. [Upgrading](#11-upgrading)
12. [Users, roles and security](#12-users-roles-and-security)
13. [Files and services on the server](#13-files-and-services-on-the-server)
14. [Troubleshooting](#14-troubleshooting)
15. [Uninstall](#15-uninstall)
19. [Known limitations](#19-known-limitations)

---

## 1. What you get

| Area | Features |
|---|---|
| **Kubernetes** | K3s install (or reuse of an existing cluster), `devops` namespace, Cluster overview, Workloads (Deployments, Pods, ReplicaSets, StatefulSets, DaemonSets, Jobs, CronJobs), Networking (Services, Ingresses), Configuration (ConfigMaps, Secrets, env vars, apply YAML), Storage (PV, PVC, StorageClasses), Monitoring (CPU/RAM per node/pod/namespace, events), live logs, file manager, YAML editor |
| **Workers (multi-VPS)** | Register any number of servers over SSH (pinned host keys), with a lightweight agent or as existing Kubernetes nodes; inventory, CPU/RAM/disk/network history, services, logs, security audit, maintenance (cordon/drain), approved K3s join/leave |
| **CI/CD Deployment API** | `POST /api/v1/deploy/{namespace}/{deployment}` for GitHub Actions, GitLab CI, Jenkins…: restricted API keys, rolling updates of one container, status, history, rollback, restart, logs, OpenAPI docs |
| **Server (VPS)** | OS/CPU/RAM/disk info, service status and restart (dashboard, nginx, K3s…), host logs, backups, audit log, application update |
| **Applications** | 8-step deploy wizard to **Kubernetes**, **standalone Docker** or an **existing VPS service**; status, URL, pods, logs, restart, rollback, delete |
| **Registry & Images** | Docker Hub search, private registries (GHCR, GitLab, Harbor, any OCI registry), tags, image metadata (digest, architecture, size, ports, volumes, health check, env) without pulling |
| **Environment variables** | Discovered from the image (ENV, labels, Docker Hub docs), editor with required/secret flags, `.env` import/export, templates; secrets go to Kubernetes Secrets / root-only env files |
| **Domain Manager** | Domains, aliases, subdomains, redirects, reverse proxy to any app; DNS and HTTP/HTTPS checks; takeover protection |
| **SSL Manager** | Let's Encrypt (HTTP-01, DNS-01, wildcards), imported certificates, auto-renewal, renew/revoke/delete/inspect, status Valid / Expiring soon / Expired / Renewal failed / Not configured |
| **Credentials Manager** | Encrypted vault (AES-256-GCM) for Docker Hub tokens, registry credentials, GitHub/GitLab tokens, SSH keys, cloud keys, DNS provider tokens, database passwords, app secrets |
| **Users** | Built-in JWT authentication with MongoDB: users, roles (ADMIN / DEVOPS / DEVELOPER), groups, profile, password change |
| **Security** | Two-factor authentication (TOTP apps, recovery codes, required per role), per-user and per-group namespace limits (`shop-*`, `team-a`…) |
| **Multi-cluster** | Saved cluster profiles (SSH or kubeconfig from the vault); each user picks their own cluster |
| **Alerts** | 11 rules (worker offline / CPU / memory / disk, certificates, failed deployments, nodes, crash-looping pods, approvals, backups) sent by e-mail, Slack, Teams, Discord or signed webhook — on firing and on resolution |
| **Backups of app data** | Kubernetes volumes (PVC) and Docker volumes, schedules, retention, optional app stop, SHA-256, restore (replace / merge) |
| **Safe deployments** | Approval before production deploys (no self-approval), scheduled deploys, Trivy vulnerability scan that blocks vulnerable images (fails closed) |
| **Policies, GitOps, costs** | Forms for quotas, default limits, autoscaling (HPA) and network-policy templates with YAML preview; read-only Argo CD / Flux status; monthly cost per namespace |
| **Languages** | English and French interface (switch in the top bar, saved per user) |

## 2. How it works

```
                    Internet
                       │  80 / 443
                ┌──────▼──────┐
                │    nginx    │  TLS for the dashboard and your domains (SSL Manager)
                └──┬───────┬──┘  other hostnames → Traefik (K3s ingress, ports 8081/8444)
                   │       │
  dashboard        │       └──────────────▶ Kubernetes apps / Docker containers / VPS services
  127.0.0.1:3000   │
        ┌──────────▼───────────┐
        │  K8s Manager backend │  user k8s-manager (unprivileged, sandboxed by systemd)
        │  (Express + React UI)│──▶ MongoDB (Docker, 127.0.0.1:27017): users, sessions, vault
        └──────────┬───────────┘──▶ kubectl (ServiceAccount kubeconfig, never sent to the browser)
                   │ signed requests over a unix socket
        ┌──────────▼───────────┐
        │      host agent      │  root, allow-listed operations only (certbot, nginx, docker,
        └──────────────────────┘  systemd, backups); every privileged action is audited
```

Three systemd services are installed and enabled at boot:

| Service | Runs as | Role |
|---|---|---|
| `k8s-manager-mongo` | root (Docker container `mongo:8.0`) | Database, bound to 127.0.0.1 |
| `k8s-manager-agent` | root | Host operations, socket `/run/k8s-manager/agent.sock` |
| `k8s-manager` | `k8s-manager` | Dashboard + API on 127.0.0.1:3000 |

The CLI (installer + host agent) and the dashboard are separate **signed release
files** on GitHub Releases; their Ed25519 signature is verified before anything is
installed. K8s Manager brings its own Node.js in `/opt/k8s-manager/runtime`: it is not
added to the PATH and does not interfere with any Node.js you install yourself.

Each release contains:

| File | Content |
|---|---|
| `install.sh` | Bootstrap installer (pins the Node.js version and its SHA-256, embeds the release public key) |
| `k8s-manager-cli-<v>.tar.gz` | CLI + installer + host agent, with dependencies |
| `k8s-manager-app-<v>.tar.gz` | Dashboard (backend + built frontend) |
| `SHA256SUMS` / `SHA256SUMS.sig` | Checksums of the three files and their Ed25519 signature |

## 3. Requirements

| | |
|---|---|
| OS | Ubuntu 20.04 / 22.04 / 24.04 or Debian 11 / 12, with systemd |
| CPU | amd64 **with AVX** (MongoDB 5+ needs it) or arm64 (ARMv8.2-A) |
| RAM | 2 GiB minimum, 4 GiB recommended |
| Disk | 10 GiB free |
| Tools | `curl` (or `wget`), `tar`, `gzip` — present on standard Ubuntu/Debian images |
| Node.js | **not required** (installed privately by `install.sh`); only the npm method needs Node.js 20.17+ |
| Access | root / sudo |
| Network | outbound HTTPS (github.com, nodejs.org, get.k3s.io, Docker Hub); inbound 80 and 443 |
| Domain (optional) | an A/AAAA record pointing to the server, for HTTPS |

Check the CPU (amd64 only):

```bash
grep -q avx /proc/cpuinfo && echo "AVX OK" || echo "No AVX: MongoDB 5+ will not run"
```

## 5. Install on a VPS

### 5.1 One-command install (recommended, no Node.js needed)

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash
```

`install.sh` first prints what it will do and asks `Continue? [y/N]`, then:

1. downloads Node.js (pinned version) from nodejs.org, checks its SHA-256 against the
   value written in the script, and puts it in `/opt/k8s-manager/runtime` (not in the PATH);
2. downloads the CLI, checks the **Ed25519 signature** of `SHA256SUMS` and the CLI
   checksum, and puts it in `/opt/k8s-manager/cli-bundle`;
3. creates the command `/usr/local/bin/k8s-manager`;
4. starts `k8s-manager init` (the wizard below), which shows its own plan and asks again.

Pass options to `init` after `bash -s --`:

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh \
  | sudo bash -s -- --domain manager.example.com --email admin@example.com --firewall
```

Options of `install.sh` itself:

| Option | Meaning |
|---|---|
| `--yes` | No confirmation (also passed to `init`) — needed when there is no terminal (cloud-init, CI) |
| `--no-init` | Only install the `k8s-manager` command; run `sudo k8s-manager init` later |
| `--from-dir <dir>` | Use a local copy of the release (`gh release download vX.Y.Z -R ayoubzarouati/k8s-manager-releases -D <dir>`) |
| `K8SM_RELEASE_BASE_URL=…` (env) | Download from a mirror instead of GitHub |

Prefer to read the script first?

```bash
curl -fsSLO https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh
less install.sh
sudo bash install.sh
```

### 5.1b Alternative: npm (if Node.js 20.17+ is already installed)

```bash
npm install -g @zarouati/k8s-manager      # installs only the CLI, runs no install scripts
sudo env "PATH=$PATH" k8s-manager init    # env "PATH=$PATH" lets sudo find the command
```

### 5.2 The setup wizard

The wizard asks for:

1. **Main domain** (leave empty to use the server IP over HTTP)
2. **Additional domains** (e.g. `www.manager.example.com`)
3. **Email** for Let's Encrypt
4. **HTTPS** yes/no
5. **Backend port** (default 3000, local only)
6. **Namespace** (default `devops`)
7. **Administrator** username and password (a strong one is generated if empty)
8. **Firewall** (ufw: SSH, 80, 443)

It then shows the full plan and asks for confirmation before changing anything.

### 5.3 What the installer does

1. Checks OS, architecture, RAM, disk, free ports, firewall, existing Kubernetes.
2. Installs `nginx`, `certbot`, `python3`, Docker (if missing).
3. Installs **K3s** (or reuses an existing one), moves Traefik to 8081/8444.
4. Creates the namespace and a `k8s-manager` ServiceAccount + kubeconfig.
5. Installs cert-manager and the `letsencrypt-prod`/`letsencrypt-staging` ClusterIssuers (when an email is given).
6. Starts MongoDB in Docker on 127.0.0.1 with generated credentials.
7. Downloads and verifies the signed application release.
8. Installs and starts the three systemd services.
9. Configures nginx; with a domain, checks DNS **before** requesting the certificate,
   obtains it from Let's Encrypt, redirects HTTP → HTTPS and enables auto-renewal.
10. Checks health and prints the summary:

```
Installation completed successfully.

Dashboard:   https://manager.example.com
HTTP:        redirects to HTTPS
SSL:         active (expires 2027-02-10)
Kubernetes:  installed (K3s v1.31.x)
Namespace:   devops
Version:     1.0.2
Admin:       admin / <generated password — shown once>
```

**Save the admin password**; it is shown only once (recover with `k8s-manager admin reset-password`).

Every step is idempotent: running `init` or `install` again resumes an interrupted
installation and skips what is already done.

### 5.4 Non-interactive examples

```bash
URL=https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh

# IP only, HTTP, generated admin password, no questions
curl -fsSL $URL | sudo bash -s -- --yes

# Domain + HTTPS + firewall, chosen admin password
curl -fsSL $URL | sudo K8SM_ADMIN_PASSWORD='Choose-A-Str0ng-Passw0rd' bash -s -- --yes \
  --domain manager.example.com --extra-domain www.manager.example.com \
  --email admin@example.com --firewall

# Once installed, the command is available directly:
sudo k8s-manager init --domain manager.example.com --email admin@example.com --staging   # test certificates
sudo k8s-manager init --existing-cluster --kubeconfig /root/.kube/config                # existing cluster
sudo k8s-manager init --skip-kubernetes                                                 # dashboard only
k8s-manager init --dry-run --domain manager.example.com --email admin@example.com       # plan only
```

(With the npm method, prefix with `sudo env "PATH=$PATH"` instead of `sudo`.)

### 5.5 DNS for HTTPS

Before running `init` with `--domain`, create at your DNS provider:

| Type | Name | Value |
|---|---|---|
| A | `manager.example.com` | public IPv4 of the server |
| AAAA (optional) | `manager.example.com` | public IPv6 of the server |

Check: `dig +short manager.example.com` must return the server IP. Ports 80 and 443
must be open in the provider's firewall (security group) as well.

### 5.6 Install on a server that already runs Kubernetes

The installer detects an existing cluster and reuses it: it never installs K3s next to
another distribution.

**1. Check the server** (requirements from §3; on amd64, MongoDB needs AVX):

```bash
grep -q avx /proc/cpuinfo && echo "AVX OK" || echo "No AVX: MongoDB will not run"
```

**2. Install**

* **The cluster is K3s**: run the normal one-command install. K3s is reused, nothing is
  reinstalled. If its Traefik holds ports 80/443 you are asked before it is moved to
  8081/8444; Ingress traffic keeps working through nginx.

  ```bash
  curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash
  ```

* **Another distribution (kubeadm, RKE2, MicroK8s, managed…)**: install only the command,
  then run the wizard with an admin kubeconfig. The dashboard creates its own
  ServiceAccount and does not keep using that kubeconfig. Kubeconfigs that run external
  programs (`exec` plugins, e.g. EKS/GKE auth helpers) are refused.

  ```bash
  curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash -s -- --no-init
  sudo k8s-manager init --existing-cluster --kubeconfig /root/.kube/config
  ```

  With a domain and HTTPS:

  ```bash
  sudo k8s-manager init --existing-cluster --kubeconfig /root/.kube/config \
    --domain manager.example.com --email admin@example.com --firewall
  ```

**3. Points to check on a server already in use**

| Topic | What to do |
|---|---|
| Ports 80/443 | Host nginx takes them. If another ingress controller (e.g. ingress-nginx with `hostPort`) or a web server (Apache, Caddy…) uses them, free them or use `--http-port` / `--https-port`. |
| cert-manager | Installed when `--email` is given. If the cluster already has it, add `--no-cert-manager`. |
| Firewall | `--firewall` enables ufw (SSH, 80, 443 only). Leave it out if the server already has rules the cluster needs (6443, NodePorts…). |
| Preview | `--dry-run` prints the plan without changing anything; the wizard also asks before applying it. |

At the end the administrator user and a generated password (shown once) are printed: sign
in at `http://<server-ip>` or your domain and change the password in **Profile**.

## 6. First login

1. Open the URL printed at the end (`https://manager.example.com` or `http://SERVER_IP`).
2. Log in with the administrator account.
3. Go to **Profile** and change the password if it was generated.
4. Go to **Users** to create accounts for your team (see [§12](#12-users-roles-and-security)).

Sessions: the access token lasts 15 minutes and is refreshed automatically; you stay
logged in for 7 days unless you log out.

## 7. Using the dashboard

| Page | What to do there |
|---|---|
| **Dashboard** | Overview of the cluster and recent activity |
| **Cluster** | Kubernetes/K3s version, nodes, component health |
| **Workloads** | Deployments, Pods, StatefulSets, DaemonSets, Jobs, CronJobs: view/edit YAML, scale, delete |
| **Deployments / Pods** | Classic deployment management, pod details, restart, logs |
| **Networking** | Services, Ingresses, exposed ports |
| **Configuration** | ConfigMaps, Secrets (values hidden unless ADMIN), deployment env vars, apply YAML |
| **Storage** | PersistentVolumes, PVCs, StorageClasses |
| **Monitoring** | CPU / memory per node, pod and namespace, pod status, events |
| **Logs** | Live logs of any pod |
| **Namespaces** | Create/delete namespaces, usage per namespace |
| **Files** | Workspace for manifests (`/var/lib/k8s-manager/workspace`), generate and deploy files |
| **Host** | VPS info, services (restart), host logs, backups, audit log, application update |
| **Workers** | All VPS servers: status, usage, Kubernetes role, details per worker (monitoring, services, logs, security, join cluster) |
| **CI/CD Deployments** | Deployment targets, API keys, operation history, per-target pipeline examples, link to the OpenAPI docs |
| **Applications** | Every app deployed through K8s Manager: status, URL, image, pods, SSL, logs, restart, rollback, delete |
| **Deploy** | The deployment wizard |
| **Registry & Images** | Search images, list tags, inspect metadata, pull to host |
| **SSL Manager** | All certificates and their status; issue, import, renew, revoke, delete, test HTTPS |
| **Domain Manager** | All domains; add, change, remove, verify DNS/HTTP/HTTPS |
| **Credentials** | The encrypted vault |
| **Users / Roles / Groups** | Account administration (ADMIN) |
| **Settings** | Cluster connection (local or remote over SSH) |

## 8. Common workflows (step by step)

### 8.1 Add a Docker Hub account

1. On Docker Hub: *Account settings → Personal access tokens → Generate* (read-only is enough to pull).
2. In K8s Manager: **Credentials → Add → Docker Hub**: username + the **access token**
   (account passwords are not accepted).
3. Click **Test**. The token is encrypted and never shown again; to change it, edit the
   credential and enter a new one.

### 8.2 Add a private registry (GHCR, GitLab, Harbor…)

**Credentials → Add → Container registry**:

| Registry | URL | Username | Token |
|---|---|---|---|
| GitHub (GHCR) | `ghcr.io` | GitHub username | PAT with `read:packages` |
| GitLab | `registry.gitlab.com` | GitLab username | deploy token / PAT with `read_registry` |
| Harbor / Quay / other | registry host, e.g. `registry.example.com` | robot/user | token or password |

Then **Test**.

### 8.3 Inspect an image

**Registry & Images** → search (Docker Hub) or type a full reference
(`nginx:1.27`, `ghcr.io/org/app:2.1`) → select the credential for private images →
**Inspect**. You see digest, platforms, size, layers, ports, volumes, health check,
user, entrypoint, labels and environment variables. No pull is needed.

### 8.4 Deploy an application (wizard)

**Deploy** → follow the 8 steps:

1. **Application**: name, target (*Kubernetes*, *Docker* or *Existing VPS service*), namespace.
2. **Image**: image + tag, registry credential if private. The image is inspected.
3. **Environment**: discovered variables are pre-filled with their source
   (image / label / documentation). Fill required ones, mark secrets as *sensitive*,
   import a `.env`, or take a value from a vault credential.
4. **Networking**: container port, replicas, optional domain.
5. **SSL**: none, a new Let's Encrypt certificate, or an existing one.
6. **Storage**: volumes / PVCs (size, mount path).
7. **Resources**: CPU/memory requests and limits, health probes.
8. **Review & Deploy**: generated manifests (secrets redacted) → **Deploy**.

After deploying, the result shows status, URL, image, namespace, pods, SSL, and buttons
for logs, restart and rollback. Everything is also in **Applications**.

What gets created:

* **Kubernetes:** Deployment, Service, Ingress (with a domain), ConfigMap (normal
  variables), Secret (sensitive variables), imagePullSecret (private registry), PVCs.
* **Docker:** container `k8sm-<name>` with restart policy and limits; variables in a
  root-only env file. If the new version is not healthy, the previous one is restored.
* **VPS service:** only an nginx route (+ HTTPS) to e.g. `http://127.0.0.1:8080`.

**Redeploying** with the same name keeps sensitive values you don't retype
(*keep stored value*). **Rollback** returns to the previous revision.

### 8.5 Declare variables in your own image

The wizard never invents variables. Document yours with labels:

```dockerfile
LABEL io.k8s-manager.env.DATABASE_URL='{"required":true,"description":"PostgreSQL URL"}'
LABEL io.k8s-manager.env.JWT_SECRET='{"required":true,"secret":true}'
LABEL io.k8s-manager.env.LOG_LEVEL='{"default":"info","pattern":"^(debug|info|warn|error)$"}'
```

### 8.6 Put an application on a domain with HTTPS

1. Create the DNS record (`A app.example.com → server IP`).
2. **Domain Manager → Add domain**: domain, aliases (`www.app.example.com`), target
   (Kubernetes app, Docker container, local address or redirect), *HTTPS on*,
   *Force HTTPS*.
3. K8s Manager checks DNS, creates the HTTP route, requests the certificate, enables
   HTTPS and verifies everything. If any step fails, the previous configuration is restored.

### 8.7 Wildcard certificate (`*.example.com`)

Wildcards require DNS-01:

1. **Credentials → Add → DNS provider** (Cloudflare, DigitalOcean, Linode, OVH or RFC 2136)
   with an API token allowed to edit the zone. Example for Cloudflare: token with
   *Zone → DNS → Edit* on the zone.
2. **SSL Manager → Issue certificate**: domains `example.com, *.example.com`,
   challenge **DNS-01**, select the DNS credential.

### 8.8 Import your own certificate

**SSL Manager → Import**: paste the certificate (with chain) and the private key. The
key/certificate match and expiry are checked; a replacement is only activated once nginx
accepts it. The private key is never shown again.

### 8.9 Renewal

Renewal is automatic (`certbot.timer`, twice a day; renews 30 days before expiry). After
each renewal nginx reloads and Kubernetes TLS secrets are re-synced. In **SSL Manager** you
can renew manually, disable auto-renewal per certificate, read renewal logs, and test HTTPS.
Status *Expiring soon* = 21 days or less left.

### 8.10 Add a VPS as a worker

1. **Credentials → Add → SSH key**: paste the private key (stays encrypted).
2. **Workers → Add worker → SSH**: host, port, user, key → **Test connection**.
3. Compare the displayed host-key fingerprint with the server
   (`for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf $f; done`), tick the confirmation, test again, **Register**.
4. Optional: **Join cluster** (typed approval) to make it a K3s worker node.

No SSH access? Use **Add worker → Agent** and run the one-line command on the server.
Details: [`docs/WORKERS.md`](docs/WORKERS.md).

### 8.11 Deploy from CI/CD (GitHub Actions, GitLab, Jenkins)

1. **CI/CD Deployments → New target**: Deployment, container, allowed image repositories, operations.
2. **API keys → New API key**: restrict it to the target(s); copy the key (shown once).
3. Add `K8S_MANAGER_URL` and `K8S_MANAGER_API_KEY` to your CI secrets and call:

```bash
curl --fail-with-body -X POST "$K8S_MANAGER_URL/api/v1/deploy/production/spotlight-backend"   -H "Authorization: Bearer $K8S_MANAGER_API_KEY" -H "Content-Type: application/json"   -d '{"image": "ayoubzarouati/spotlight-backend:v2.4.0", "wait": true, "timeout": 180, "autoRollback": true}'
```

The call returns 200 only when the rolling update really completed (422/504 with an error code
otherwise). The **Documentation** tab generates full pipelines per target; the interactive API
reference is at `/api/v1/docs/`. Details: [`docs/CICD_API.md`](docs/CICD_API.md).

### 8.12 Rotate the vault master key

```bash
sudo k8s-manager vault rotate-key
sudo k8s-manager restart          # credentials are re-encrypted with the new key at startup
```

### 8.13 Turn on two-factor authentication

1. **Profile → Two-factor authentication → Set up**: scan the QR code with Google Authenticator,
   Microsoft Authenticator, Authy, 1Password… and type the 6-digit code.
2. Save the 10 recovery codes (each works once if you lose your phone).
3. Admins can require 2FA for whole roles in **Users → Security policy**; users without it must set it
   up at their next sign-in. A lost phone: **Users → Reset 2FA**, or on the server
   `sudo k8s-manager admin reset-password <user>` (also clears 2FA).

### 8.14 Limit a user or a team to some namespaces

**Users → Namespaces** (or **Groups → Namespaces** for a whole team): enter patterns such as
`shop-*, team-a, *-staging`. The account then only sees and changes those namespaces (lists,
YAML apply, logs, deployments, CI/CD, backups, costs). Limited accounts cannot use cluster-wide
features: raw kubectl, nodes, workers, host, file manager, SSL/domains, other clusters. Admins are
never limited.

### 8.15 Work with several clusters

1. Store a kubeconfig (**Credentials → Kubeconfig**) or an SSH key for a server that has kubectl.
2. **Clusters → Add cluster**, then **Use**. Every page now shows that cluster — for you only; other
   users keep their own. The cluster name is shown in the top bar (click it to switch).
   Kubeconfigs that run external programs (`exec` plugins) are refused. Infrastructure pages
   (Workers, CI/CD, Backups, Alerts, SSL, Domains, Applications) always use the local cluster.

### 8.16 Alerts

1. **Credentials**: add an *SMTP server* (e-mail) or a *Chat / webhook URL* (Slack, Teams, Discord
   or a generic webhook with an optional signing secret).
2. **Alerts → Channels → New channel**, then **Test**.
3. **Alerts → Rules → Add recommended rules**, then edit each rule to choose its channels and thresholds.
   Firing alerts also appear in the bell; acknowledge or silence them for an hour.
   Generic webhooks are signed: `x-k8smanager-signature: sha256=HMAC(secret, "<timestamp>.<body>")`.

### 8.17 Back up and restore application data

**Backups → New backup policy**: choose a PVC (and the Deployment using it, to stop it during the
backup for consistent database files) or a Docker volume (admins), a frequency (manual, hourly, every
6/12 h, daily or weekly at a UTC time) and how many archives to keep. **Restore** asks you to type the
volume name; *Replace* deletes the current data first, *Merge* only overwrites files. Archives live in
`/var/lib/k8s-manager/app-backups` — copy important ones off the server.

### 8.18 Approvals, scheduled deploys and image scanning

Edit a CI/CD target: **Require approval** (who may approve, expiry) and/or **Scan the image (Trivy)**
(block from CRITICAL / HIGH / MEDIUM / LOW). Protected deploys wait in the **Waiting** panel of
CI/CD (`202` with `status: pending_approval` for API callers); the requester can never approve
their own request. **Schedule for later** (or `"scheduleAt"` in the API, up to 30 days) runs the
rollout at the chosen time. If the scanner is unavailable the deployment is refused. On
**Registry & Images**, **Scan vulnerabilities** shows the findings for any image.

### 8.19 Policies, GitOps and costs

* **Policies**: quotas, default limits, autoscaling and network-policy templates; **Preview** shows
  the YAML, **Apply** creates or updates it.
* **GitOps**: read-only sync/health of Argo CD Applications and Flux Kustomizations/HelmReleases.
* **Costs**: set each server's **Monthly cost** in Workers (or a default price in Costs). The
  monthly price of each node is split between namespaces by the CPU and memory their running pods
  request — an estimate, not an invoice.

### 8.20 Language

Click **EN / FR** in the top bar (or **Profile → Language**). The choice is saved on your account.

## 9. CLI reference

Run `k8s-manager <command> --help` for every option. Commands that change the system need `sudo`.

| Command | Purpose |
|---|---|
| `init` | Interactive first-time setup |
| `install` | Non-interactive install / repair / resume using the saved configuration |
| `configure` | Change domain, email, ports, firewall… and re-apply |
| `start` / `stop` / `restart` | Control MongoDB, the agent and the dashboard |
| `status [--json]` | Services, health, version and URL |
| `doctor [--json]` | Full diagnosis with suggested fixes (exit code 1 on problems) |
| `update [version]` | Install another dashboard release (backup first, automatic rollback if unhealthy) |
| `upgrade [version] [--from-dir <dir>]` | Upgrade the CLI (and its Node.js runtime) to a new release, then re-apply. Uses the signed `install.sh` for a bootstrap install, npm for an npm install |
| `backup [--list]` | Back up configuration, secrets, certificates and the database |
| `restore <id> [--skip-database]` | Restore a backup |
| `admin reset-password <user>` | Account recovery (grants ADMIN, creates the user if missing) |
| `vault rotate-key` | New credentials-vault master key |
| `uninstall [--purge] [--remove-backups] [--remove-kubernetes]` | Remove K8s Manager |

Options of `init` / `install` / `configure`:

| Option | Meaning |
|---|---|
| `--domain <d>` | Dashboard domain (HTTPS with `--email`) |
| `--extra-domain <d>` | Additional dashboard domain (repeatable or comma separated) |
| `--email <e>` | Let's Encrypt / cert-manager email |
| `--namespace <n>` | Kubernetes namespace (default `devops`) |
| `--port <p>` | Backend port on 127.0.0.1 (default 3000) |
| `--http-port` / `--https-port` | Public ports (default 80 / 443) |
| `--skip-kubernetes` | Do not install or manage Kubernetes |
| `--existing-cluster --kubeconfig <file>` | Manage an existing cluster |
| `--k3s-version <v>` | Pin K3s (e.g. `v1.31.4+k3s1`) |
| `--app-version <v>` | Dashboard release to install |
| `--artifact <path\|url>` | Install from a local/remote artifact (still signature-checked) |
| `--release-url <url>` | Base URL of release downloads |
| `--admin-user`, `--admin-email`, `--admin-password-file` | First administrator (or `K8SM_ADMIN_PASSWORD`) |
| `--no-tls` | Domain over HTTP only |
| `--no-cert-manager` | Do not install cert-manager |
| `--firewall` / `--no-firewall` | Enable ufw (keeps SSH open) / leave the firewall alone |
| `--skip-dns-check` | Request certificates without checking DNS |
| `--staging` | Let's Encrypt staging certificates |
| `--mongo-image <img>` | MongoDB image (default `mongo:8.0`) |
| `--only <steps>` | Run only some steps |
| `--allow-unsupported` | Continue on an unsupported OS release |
| `--dry-run` | Show what would be done |
| `-y, --yes` | No confirmations |
| `--force` | Redo steps even if they look complete |
| `-v, --verbose` | Stream command output |

## 10. Day-to-day operations

```bash
k8s-manager status                         # is everything running?
sudo k8s-manager doctor                    # diagnose problems
sudo k8s-manager restart

# Change the domain or add HTTPS later
sudo k8s-manager configure --domain new.example.com --email admin@example.com

# Update the dashboard (backup first, rollback if unhealthy)
sudo k8s-manager update                    # latest
sudo k8s-manager update 1.1.0              # specific version

# Update the CLI itself
sudo k8s-manager upgrade                   # latest (CLI + Node.js runtime + matching dashboard)
sudo k8s-manager upgrade 1.1.0

# Backups
sudo k8s-manager backup
sudo k8s-manager backup --list
sudo k8s-manager restore <id>

# Forgotten password
sudo k8s-manager admin reset-password admin

# Logs
journalctl -u k8s-manager -f               # dashboard
journalctl -u k8s-manager-agent -f         # host agent
journalctl -u k8s-manager-mongo -f         # database
sudo tail -f /var/log/k8s-manager-agent/audit.log
```

kubectl on the server: `sudo k3s kubectl get pods -n devops`.

Upgrading to a new version (from GitHub, a private release or a local build): see [§11](#11-upgrading).

## 11. Upgrading

There are two kinds of upgrade:

| Command | What it upgrades | When to use it |
|---|---|---|
| `sudo k8s-manager upgrade [version]` | **Everything**: CLI + host agent + private Node.js runtime + dashboard, then re-applies services and configuration | Normal way to move to a new version |
| `sudo k8s-manager update [version]` | **Dashboard only** (backend + web UI) | Quick dashboard update, or going back to a previous dashboard version |

**What is kept:** users, roles, groups, sessions, the credentials vault, configuration
(`/etc/k8s-manager`), certificates, domains, deployed applications and Kubernetes
workloads. The database and `/etc/k8s-manager` are never replaced.

**Every download is verified**: the Ed25519 signature of `SHA256SUMS` and the SHA-256 of
each file. A modified or corrupted file is refused and nothing is changed.

### 11.1 Before upgrading

```bash
sudo k8s-manager status          # everything healthy?
sudo k8s-manager backup          # safety copy (config, secrets, certificates, database)
```

`update` takes a backup automatically; for `upgrade`, take one yourself.

### 11.2 Upgrade from GitHub (public repository)

```bash
sudo k8s-manager upgrade           # latest release
sudo k8s-manager upgrade 1.0.3     # a specific version
```

### 11.3 Servers installed before 1.3.1 (old release URL)

Up to 1.3.0, releases were downloaded from the source repository, which is now private. Servers
installed with those versions still have the old URL in `/etc/k8s-manager/config.json`,
so `update` / `upgrade` fail there. Move them once to the public releases repository:

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh \
  | sudo bash -s -- --yes --no-init       # installs the new CLI only
sudo k8s-manager upgrade --force          # re-applies the installation and the matching dashboard
```

From 1.3.1 on, the CLI replaces the old URL by the new one automatically; servers that
use a mirror (`--release-url`) keep it.

### 11.5 Installed with npm instead of install.sh

```bash
sudo env "PATH=$PATH" k8s-manager upgrade          # npm install -g, then re-apply
```

### 11.6 What `upgrade` does

1. Checks the signature of the new release's `install.sh`.
2. Runs it with `--no-init`: installs the new Node.js runtime and CLI (signature and checksums checked).
3. Runs `k8s-manager install --yes --app-version <new>`: refreshes the host agent, systemd
   services and nginx, installs the new dashboard release and restarts the services.
4. Checks health.

### 11.7 After upgrading

```bash
k8s-manager --version        # new version
k8s-manager status           # Application: <new version>, Health: healthy
```

In the browser press **Ctrl+F5** (Cmd+Shift+R on macOS) to load the new interface.
You stay logged in.

### 11.8 Going back

* `update` rolls back **automatically** if the new dashboard is not healthy.
* The last 3 dashboard releases stay in `/opt/k8s-manager/releases/`; return to one with
  `sudo k8s-manager update <previous version>` (add `--artifact <file>` for a private or local release).
* Full return to the state before the upgrade:

  ```bash
  sudo k8s-manager backup --list
  sudo k8s-manager restore <backup id>
  ```

### 11.9 Upgrade problems

| Problem | Fix |
|---|---|
| "already installed" | You are already on that version; add `--force` to reinstall it |
| `404` / "not found" when downloading | Release not published, or the repository is private → use §11.3 |
| "checksum mismatch" / "signature verification FAILED" | File corrupted or modified; nothing was changed. Download it again |
| Dashboard unhealthy after the upgrade | `sudo k8s-manager doctor`, `journalctl -u k8s-manager -n 100`; go back with §11.8 |
| Old interface still shown | Clear the browser cache (Ctrl+F5) |

## 12. Users, roles and security

| Role | Can do |
|---|---|
| **ADMIN** | Everything: users/roles/groups, credentials, domains, SSL, host operations, updates |
| **DEVOPS** | Cluster, workloads, deployments, images, read host info, use (not manage) credentials |
| **DEVELOPER** | Dashboard, logs, own profile |

Groups can carry roles; a user's effective roles = own roles + group roles.
Users and groups can also be limited to namespace patterns (effective access = union of the
user's and their groups' patterns); ADMIN is never limited.

Security measures:

* Passwords hashed with argon2id (minimum 12 characters, upper/lower case and digit);
  5 failed logins lock the account for 15 minutes; login rate limit in the app and in nginx.
* Optional two-factor authentication (TOTP, RFC 6238): the secret is encrypted with the vault
  key, codes cannot be replayed, recovery codes are stored hashed; admins can require it per role.
* JWT access tokens (15 min) kept in memory; refresh token in an HttpOnly, SameSite=Strict
  cookie, rotated at every use, reuse detection revokes the session.
* The dashboard runs unprivileged and sandboxed; root operations go only through the host
  agent (signed, single-use requests, allow-listed operations, RBAC, audit). No shell is
  ever exposed to the browser.
* Credentials encrypted with AES-256-GCM; the master key is outside the database
  (`/etc/k8s-manager/vault.key`); secrets are never returned to the browser or written to logs.
* Private keys of certificates stay in root-only files.
* Secrets generated at install time; nothing hard-coded. Release artifacts signature-checked.
* The Kubernetes API port is not opened by the firewall.

## 13. Files and services on the server

| Path | Content |
|---|---|
| `/etc/k8s-manager/` | `config.json`, `app.env`, `mongo.env`, `agent.key`, `vault.key`, `kubeconfig`, `domains.json`, imported certs, install state |
| `/opt/k8s-manager/` | `runtime/` (private Node.js), `cli-bundle/` (CLI from install.sh), `cli/` (host agent), `releases/<v>` + `current` symlink |
| `/usr/local/bin/k8s-manager` | Command created by install.sh |
| `/var/lib/k8s-manager/` | Dashboard data, file workspace |
| `/var/lib/k8s-manager-mongo/` | MongoDB data |
| `/var/lib/k8s-manager-agent/` | Docker app revisions |
| `/etc/letsencrypt/` | Let's Encrypt certificates (certbot) |
| `/var/backups/k8s-manager/` | Backups |
| `/var/log/k8s-manager*/` | Installer log, audit logs, SSL events |
| `/etc/nginx/sites-available/k8s-manager*` | Generated nginx configuration |

## 14. Troubleshooting

Start with `sudo k8s-manager doctor` — it checks every component and suggests fixes.

| Problem | Fix |
|---|---|
| `k8s-manager: command not found` | Bootstrap install: re-run `install.sh --no-init` to recreate `/usr/local/bin/k8s-manager`. npm install with sudo: use `sudo env "PATH=$PATH" k8s-manager …` |
| `install.sh`: "No terminal to confirm on" | Add `--yes`: `curl … \| sudo bash -s -- --yes` |
| `install.sh`: checksum or signature mismatch | The download is corrupted or was tampered with; nothing was installed. Retry, and report it if it persists |
| Installation interrupted | Run `sudo k8s-manager install` again — it resumes |
| "DNS does not point to this server" | Fix the A record, wait for propagation (`dig +short domain`), retry. `--skip-dns-check` only if you know DNS is correct (e.g. behind a proxy) |
| Let's Encrypt fails | Port 80 must be reachable from the Internet (provider firewall). Test with `--staging` first to avoid rate limits |
| Cloudflare proxy (orange cloud) | Use DNS-01 with a Cloudflare credential, or switch the record to DNS-only during issuance |
| MongoDB does not start | `journalctl -u k8s-manager-mongo`; on amd64 check AVX (see §3) |
| Port 80/443 already used | Stop the other web server (Apache, Caddy…) or use `--http-port/--https-port` |
| Dashboard shows 502 | `sudo k8s-manager restart`, then `journalctl -u k8s-manager -n 100` |
| Locked out | `sudo k8s-manager admin reset-password admin` |
| Private image pull fails | **Credentials → Test**; for Docker Hub use an access token; check the image path |
| Application stuck in Pending | **Monitoring → Events** or `sudo k3s kubectl describe pod <pod> -n <ns>` (often resources or PVC) |
| Update broke something | `update` rolls back automatically; or `sudo k8s-manager update <previous version>` |

## 15. Uninstall

```bash
sudo k8s-manager uninstall                       # remove services, keep data and K3s
sudo k8s-manager uninstall --purge               # also config, secrets, database, logs
sudo k8s-manager uninstall --purge --remove-backups
sudo k8s-manager uninstall --remove-kubernetes   # also K3s (only if K8s Manager installed it) — destroys all workloads
npm uninstall -g @zarouati/k8s-manager           # only for the npm method (uninstall already removes install.sh's files)
```

## 19. Known limitations

Tested end to end on a fresh Ubuntu 24.04 with a test ACME server (Pebble) and a
private test registry, including the no-Node.js `install.sh` install, `upgrade` and
`uninstall`. **Not yet tested** against:

* the real Let's Encrypt (needs a public domain — try `--staging` first),
* DNS-01 with a real DNS provider account,
* private Docker Hub repositories, GHCR and GitLab with real tokens,
* cert-manager mode for applications,
* a second real VPS joining the K3s cluster (the join flow is verified up to the K3s agent installation).

Cluster selection is per user since 1.1.0 (it was shared by all users before).
Image scanning needs the host agent and internet access the first time (Trivy downloads its
vulnerability database, ~60 MB, into the `k8sm-trivy-cache` Docker volume).
Alerts: e-mail delivery depends on your SMTP server; Slack/Teams/Discord were not tested against the
real services (the signed generic webhook was). Prometheus / Grafana are planned for a later version;
metrics currently come from metrics-server and the workers' agents.

Docker standalone apps use the image's own `HEALTHCHECK` (or "still running after 10 s")
to decide whether a new revision is healthy.
