# minio-infra

[![Lint](https://github.com/716SKITT/minio-ansible/actions/workflows/lint.yml/badge.svg)](https://github.com/716SKITT/minio-ansible/actions/workflows/lint.yml)

Ansible role for deploying a fault-tolerant [MinIO](https://min.io/) cluster on bare-metal Red Hat hosts, with active-active georeplication between two data centers.

---

## Contents

- [Architecture](#architecture)
- [Fault tolerance](#fault-tolerance)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Variables](#variables)
- [Inventory](#inventory)
- [Role: what each task does](#role-what-each-task-does)
- [Secrets](#secrets)
- [Partial deploys](#partial-deploys)
- [Known limitations](#known-limitations)

---

## Architecture

```
        DC1                              DC2
┌─────────────────────┐      ┌─────────────────────┐
│  dc1-node1          │      │  dc2-node1          │
│  /data1 /data2      │      │  /data1 /data2      │
│                     │      │                     │
│  dc1-node2          │      │  dc2-node2          │
│  /data1 /data2      │      │  /data1 /data2      │
│                     │      │                     │
│  Cluster DC1        │◄────►│  Cluster DC2        │
│  (distributed)      │ Site │  (distributed)      │
│  4 drives, EC:2     │ Repl │  4 drives, EC:2     │
└─────────────────────┘      └─────────────────────┘
```

- **2 independent MinIO distributed clusters** — one per data center
- **MinIO Site Replication** — active-active replication between clusters
- **Each node**: 2 × 512 GB disks → `/data1`, `/data2` (XFS)
- **Erasure coding**: EC:2 across 4 drives (2 data + 2 parity)

### Capacity

| | Value |
|---|---|
| Raw per cluster | 4 × 512 GB = 2 TB |
| Usable per cluster (EC:2) | 1 TB |
| Effective capacity (with replication) | **1 TB** |
| Redundancy | data lives in both DCs |

---

## Fault tolerance

### Disk level (erasure coding EC:2)

Each cluster has 4 drives. MinIO uses EC:2: 2 data shards + 2 parity shards.

- The cluster **stays up** if it loses any **2 of its 4 drives**
- Losing 3+ drives puts the cluster into read-only mode until recovery

### Node level

- Write quorum: **2 of 4 drives**
- The cluster survives a **full node outage** (2 drives lost, 2 remain)
- Reads and writes continue with one node down

### Data center level (Site Replication)

- Site Replication is **active-active**: either cluster serves reads and writes
- If one DC goes down entirely, the other keeps serving traffic — **no failover needed**
- Replication is asynchronous: a network split doesn't lose data, it re-syncs once connectivity is restored
- Everything is replicated: objects, buckets, IAM policies, users, service accounts

### What gets replicated, what doesn't

| Replicated | Not replicated |
|---|---|
| Objects (PUT/DELETE) | In-flight multipart uploads |
| Buckets and their settings | Lifecycle locks mid-transition |
| IAM: users, policies, roles | |
| Service accounts | |
| Bucket notification configs | |

---

## Requirements

### Control node

```bash
ansible-galaxy collection install community.general ansible.posix
```

### Managed nodes

- Red Hat Enterprise Linux 8/9
- Python 3
- SSH access from a sudo-capable user
- Network reachability between all nodes (port 9000)
- All nodes resolvable by DNS (names used in `minio_volumes` must resolve from every node)

### Package repository

MinIO isn't in the standard RHEL repos. RPMs need to be pre-loaded into a yum-hosted repository (e.g. Nexus, Artifactory) that your nodes can reach:

| Package | Upstream source |
|---|---|
| `minio-<version>.x86_64.rpm` | `https://dl.min.io/server/minio/release/linux-amd64/archive/` |
| `mc-<version>.x86_64.rpm` | `https://dl.min.io/client/mc/release/linux-amd64/archive/` |

Point `nexus_base_url` in `group_vars/all.yml` at your own repository.

---

## Quick start

```bash
# 1. Update inventory and variables (see sections below)

# 2. Check connectivity
ansible minio -m ping

# 3. Deploy both clusters
MINIO_ROOT_PASSWORD=yourpassword ansible-playbook playbooks/deploy.yml

# 4. Set up Site Replication (one-time)
MINIO_ROOT_PASSWORD=yourpassword ansible-playbook playbooks/site_replication.yml
```

---

## Variables

### `group_vars/all.yml` — shared

| Variable | Default | Description |
|---|---|---|
| `minio_root_user` | `lookup('env', 'MINIO_ROOT_USER')` | Root user login |
| `minio_root_password` | `lookup('env', 'MINIO_ROOT_PASSWORD')` | Root user password (**required**) |
| `minio_version` | `lookup('env', 'MINIO_VERSION')` | MinIO RPM version |
| `mc_version` | `lookup('env', 'MC_VERSION')` | mc RPM version |
| `nexus_base_url` | — | URL of your yum repository (**adjust this**) |
| `minio_user` | `minio-user` | System user the service runs as |
| `minio_group` | `minio-user` | System group |
| `minio_api_port` | `9000` | MinIO S3 API port |
| `minio_console_port` | `9001` | Web console port |
| `minio_erasure_code_parity` | `2` | Number of parity shards (EC:N) |
| `firewalld_minio_ports` | `[22/tcp, 9000/tcp, 9001/tcp]` | Ports opened in firewalld |

### `group_vars/dc1.yml` and `dc2.yml` — per-DC

| Variable | Description |
|---|---|
| `minio_site_name` | Site name for Site Replication (`dc1`, `dc2`) |
| `minio_volumes` | `MINIO_VOLUMES` string using MinIO's expansion syntax |

Example `minio_volumes`:
```
http://dc1-node1:9000/data{1...2} http://dc1-node2:9000/data{1...2}
```

### `roles/minio/defaults/main.yml` — role defaults

| Variable | Default | Description |
|---|---|---|
| `minio_erasure_code_parity` | `2` | EC parity (overridden from `all.yml`) |
| `minio_prometheus_auth_type` | `public` | Auth mode for the Prometheus endpoint |

### Per-host variables (in `inventory/hosts.yml`)

| Variable | Description |
|---|---|
| `ansible_host` | Node's DNS name |
| `minio_disks` | List of disks: `[{dev: /dev/sdb, path: /data1}, ...]` |

---

## Inventory

File: `inventory/hosts.yml`

Nodes are split into `dc1` and `dc2` groups, both under a parent `minio` group.
`minio_volumes` and `minio_site_name` are set at the group level (`group_vars/dc1.yml`).
`minio_disks` and `ansible_host` are set at the host level.

**Important**: the node names used inside `minio_volumes` must exactly match DNS names resolvable from every node in the cluster — this is not necessarily the same as `ansible_host`, which is only used by the control node for SSH.

---

## Role: what each task does

### `packages.yml`
- Installs system dependencies: `xfsprogs`, `python3-firewall`, `policycoreutils-python-utils`
- Adds a yum repository pointing at your package mirror
- Installs `minio` and `mc` via `dnf`

### `install.yml`
- Creates the `minio-user` system user and group
- Creates `/etc/minio/` with `750` permissions
- Renders `/etc/minio/minio.env` from a template
- Renders the `minio.service` systemd unit

### `disks.yml`
- Checks for an existing filesystem on each disk (safe to re-run)
- Creates XFS on empty disks
- Creates `/data1`, `/data2` mount points owned by `minio-user`
- Mounts disks with `noatime` and persists the entry in `/etc/fstab`

### `firewall.yml`
- Installs and starts `firewalld`
- Opens ports `22`, `9000`, `9001` (permanent + immediate)

### `selinux.yml`
- Allows ports 9000 and 9001 under SELinux (`semanage port`)
- Sets the `var_t` context on the data directories
- Applies the context via `restorecon`

### `service.yml`
- Enables and starts the `minio` service
- Waits for port 9000 to come up (120s timeout)

Tasks run in this order: `packages → install → disks → firewall → selinux → service` — `install` creates the `minio-user` account before `disks` tries to `chown` the mount points to it.

---

## Secrets

No vault. Secrets are passed through environment variables.

| Env var | Required | Description |
|---|---|---|
| `MINIO_ROOT_PASSWORD` | **yes** | MinIO root user password |
| `MINIO_ROOT_USER` | no | Login (default: `minioadmin`) |
| `MINIO_VERSION` | no | MinIO version (default in `all.yml`) |
| `MC_VERSION` | no | mc version (default in `all.yml`) |

---

## Partial deploys

```bash
# Just one DC
ansible-playbook playbooks/deploy.yml --limit dc1

# Just one node
ansible-playbook playbooks/deploy.yml --limit dc1-node1

# Just package installation
ansible-playbook playbooks/deploy.yml --tags packages

# Just refresh config and restart
ansible-playbook playbooks/deploy.yml --tags install

# Just firewall
ansible-playbook playbooks/deploy.yml --tags firewall
```

Tags match the task file names: `packages`, `install`, `disks`, `firewall`, `selinux`, `service`.

---

## Known limitations

This role was built for a specific 4-node, 2-DC topology and hasn't been exercised against a live cluster in this form — treat it as a well-structured starting point, not a battle-tested one. A few things worth knowing before you rely on it:

- **No vault** — secrets go through plain environment variables, by design, to keep the barrier to entry low. Wire in `ansible-vault` or an external secrets manager before using this against anything real.
- **`mc alias set` takes the root password on the command line** in `playbooks/site_replication.yml` (masked from Ansible output via `no_log`, but still visible to anyone with `ps` access on the control node during the run).
- **Site Replication setup is one-shot and not idempotent beyond a basic "already configured" check** — it doesn't reconcile drift if replication is partially configured or torn down on one side.
- **Pinned MinIO/mc versions** in `group_vars/all.yml` will go stale; bump them deliberately rather than tracking `latest`.
