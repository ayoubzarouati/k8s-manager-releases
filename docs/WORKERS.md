# Workers Manager

Manage all your VPS servers from one dashboard: inventory, health, metrics history,
services, logs, security posture, maintenance and Kubernetes membership.

## 1. Registration modes

| Mode | How | What you get |
|---|---|---|
| **SSH** (recommended) | Store the private key in **Credentials → SSH key**, then **Workers → Add worker → SSH** | Everything: inventory, metrics every minute, services, logs, restarts, security audit, preparation, Kubernetes join |
| **Agent** | **Add worker → Agent**, run the displayed command on the server as root | Metrics every minute (bash + systemd timer, outbound HTTPS only); no remote commands |
| **Kubernetes node** | **Add worker → Kubernetes node → Import** | Readiness, metrics-server usage, pods per node, without SSH |

### SSH registration step by step

1. Fill name, host, port, user and choose the SSH key.
2. **Test connection** checks the network, then shows the server's host key fingerprint.
   Compare it with the server (`for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf $f; done`)
   and tick **I verified this fingerprint**.
3. **Test with confirmed key** authenticates, detects the OS (Ubuntu 20.04/22.04/24.04, Debian 11/12
   are fully supported), resources, privileges (root / passwordless sudo), Docker, K3s or kubelet.
4. **Register worker**. The fingerprint is pinned: if the server later presents another key,
   connections are refused with `HOST_KEY_MISMATCH` (possible man-in-the-middle). After a
   legitimate reinstall, remove the worker and add it again.

Password authentication is intentionally not supported — use keys.

### Agent

```bash
curl -fsSL https://<dashboard>/api/v1/workers/agent.sh | sudo bash -s -- --url https://<dashboard> --token enr_…
sudo bash agent.sh --uninstall      # removal
```

The enrollment token is single-use and valid one hour. The agent's own credential is stored
hashed on the dashboard and in a root-only file on the server. Use HTTPS: over plain HTTP the
credential and metrics are not encrypted (the dashboard warns you).

## 2. Statuses

`online` · `offline` (no heartbeat for 3 minutes) · `connecting` · `unreachable` (SSH failed) ·
`maintenance` · `error` (e.g. host key mismatch) · `pending` (agent not enrolled yet).

## 3. Worker page

| Tab | Content |
|---|---|
| Overview | Hostname, IPs, OS, CPU, RAM, disk, uptime, privileges, runtimes, current usage; *Install dependencies* (curl, CA certificates, iptables) |
| Kubernetes | Node, roles, readiness, kubelet, runtime, allocatable resources, labels, taints, pods on the node; link to an existing node |
| Monitoring | CPU, memory, disk, load, network in/out — 1 h, 6 h, 24 h, 7 d (7-day retention) |
| Services | docker, containerd, k3s, k3s-agent, kubelet, nginx, ssh, ufw, agent — restart for the allowed ones |
| Logs | journald: system, kernel, ssh, docker, containerd, k3s, k3s-agent, kubelet, agent |
| Security | Pinned host key, connection, sshd settings, firewall, pending security updates, reboot required, failed units, listening ports |
| Operations | Preparation, drains, joins/leaves with their live logs |

Maintenance: the worker is flagged; if it is a node it is **cordoned** (and optionally
**drained**, keeping DaemonSets). Ending maintenance uncordons it.

## 4. Joining a worker to the K3s cluster

Requirements: SSH worker with root or passwordless sudo, supported OS, no Kubernetes yet, and
the K3s API server (port 6443) reachable from the worker.

**Join cluster** asks for the API server URL (detected from the control-plane node), node name,
labels and taints, and an explicit approval (type the worker name). Then K8s Manager:

1. creates a **30-minute** K3s bootstrap token on the server (host agent, root);
2. when ufw is active, opens 6443/tcp, 10250/tcp, 8472/udp and 51820-51821/udp **for the
   worker's IP only**;
3. checks that the worker reaches `https://<server>:6443/ping`;
4. writes the token through SSH standard input into `/etc/rancher/k3s/k8s-manager-join-token`
   (root, 0600) — never on a command line, never logged;
5. installs the K3s agent with the server's exact version, the node name, labels and taints;
6. waits until the node is `Ready` and links it to the worker.

**Leave cluster** drains the node, deletes it, uninstalls the K3s agent and removes the firewall
rules. Existing clusters other than the local K3s can be linked/monitored but not joined.

Note: if the API server is reached through a public IP that is not on the server's own
interfaces, add it to the K3s certificate (`--tls-san <ip>` in `/etc/rancher/k3s/config.yaml`).

## 5. Permissions

ADMIN and DEVOPS see workers; every change, remote command, join and enrollment is ADMIN-only
and written to the audit log.
