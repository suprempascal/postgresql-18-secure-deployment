# 01 — Linux Environment Discovery

## 1. Purpose

This document describes the initial infrastructure assessment performed before deploying PostgreSQL 18.

The objective is to identify the operating system, network configuration, system resources, storage architecture and existing services on both database servers.

The assessment covers two Ubuntu 24.04.5 LTS containers:

- **Production server:** `asrc-pg-pascal`
- **Backup server:** `asrc-bkp-pascal`

The collected information establishes the initial state of the environment and provides a technical reference for subsequent deployment and security operations.

## 2. Infrastructure Overview

The environment consists of two Docker containers hosted on an external infrastructure.

| Component | Production | Backup |
|---|---|---|
| Hostname | `asrc-pg-pascal` | `asrc-bkp-pascal` |
| Operating system | Ubuntu 24.04.5 LTS | Ubuntu 24.04.5 LTS |
| Kernel | 6.8.0-147-generic | 6.8.0-147-generic |
| Architecture | x86_64 | x86_64 |
| Container environment | Docker | Docker |
| Initial PostgreSQL state | Not installed | Not verified |

Both containers are accessed remotely through SSH.

## 3. Production Server Discovery

### 3.1 Operating System

The following commands were used:

```bash
whoami
id
hostname
cat /etc/os-release
uname -a
```

Observed results:

| Parameter | Value |
|---|---|
| Hostname | `asrc-pg-pascal` |
| Distribution | Ubuntu |
| Version | 24.04.5 LTS |
| Codename | Noble Numbat |
| Kernel | 6.8.0-147-generic |
| Architecture | x86_64 |
| Administrative account | root |

### 3.2 Network Configuration

Network interfaces were identified using:

```bash
ip -br addr
ip route
```

Observed interfaces:

| Interface | IPv4 address | Network |
|---|---|---|
| eth0 | 10.0.50.3/24 | 10.0.50.0/24 |
| eth1 | 172.18.0.101/16 | 172.18.0.0/16 |
| eth2 | 10.0.51.3/24 | 10.0.51.0/24 |
| eth3 | 10.0.3.66/24 | 10.0.3.66/24 |
| lo | 127.0.0.1/8 | Loopback |

Default route:

```text
default via 172.18.0.1 dev eth1
```

The server has four network interfaces connected to different IP networks.

### 3.3 DNS Configuration

The resolver configuration was inspected with:

```bash
cat /etc/resolv.conf
```

Observed configuration:

```text
nameserver 127.0.0.11
search online.net
options ndots:0
```

The address `127.0.0.11` corresponds to Docker's embedded DNS resolver.

### 3.4 System Resources

Initial resource inspection was performed using:

```bash
nproc
free -h
df -h
```

The container reported the following values:

| Resource | Observed value |
|---|---:|
| Visible CPU count | 12 |
| Reported memory | 31 GiB |
| Reported available memory | 14 GiB |
| Swap | 1 GiB |
| Root filesystem size | 456 GiB |

These values represent the resources visible from the container and do not necessarily correspond to its effective resource limits.

### 3.5 Docker Resource Constraints

The cgroup configuration was inspected using:

```bash
cat /sys/fs/cgroup/cpu.max
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
```

Observed results:

| Parameter | Value |
|---|---:|
| CPU quota | 100000 |
| CPU period | 100000 |
| Effective CPU quota | 1 CPU |
| Memory limit | 1 GiB |
| Memory usage at inspection | Approximately 10.5 MiB |

The CPU quota indicates that the container can consume the equivalent of one CPU core.

The memory limit is 1 GiB, despite the larger memory capacity reported by the general system memory inspection.

This demonstrates the importance of inspecting cgroup limits when assessing resources allocated to Docker containers.

### 3.6 Storage and Persistence

The following commands were used:

```bash
findmnt
lsblk
```

The root filesystem uses the `overlay` filesystem.

Several directories are mounted from persistent storage managed by the Docker host.

Observed persistent mount points include:

| Container path | Purpose |
|---|---|
| `/etc/postgresql` | PostgreSQL configuration |
| `/var/lib/postgresql` | PostgreSQL data |
| `/var/log/postgresql` | PostgreSQL logs |
| `/home/pinpin` | User home directory |
| `/root` | Root home directory |
| `/srv` | Additional persistent storage |
| `/var/spool/cron/crontabs` | Cron configuration |

The presence of these mounts indicates that important configuration and data directories are stored outside the container's writable overlay layer.

This information will be relevant during the server reconstruction exercise.

### 3.7 Running Processes and Listening Ports

The following commands were used:

```bash
ps aux --sort=-%mem
ps -ef
ss -tulnp
```

The main processes observed were:

- `tini`
- `entrypoint.sh`
- `cron`
- `sshd`

The SSH service was listening on TCP port 22.

No PostgreSQL process or TCP listener on port 5432 was observed.

### 3.8 Initial PostgreSQL State

The following checks were performed:

```bash
dpkg -l | grep -i postgresql
command -v psql
command -v pg_lsclusters
pgrep -a postgres
ss -lntp | grep ':5432'
```

No PostgreSQL package, command, running process or listening PostgreSQL port was detected.

**Conclusion:** PostgreSQL was not installed on the production container at the time of the initial assessment.

## 4. Backup Server Discovery

### 4.1 Operating System

The backup container was inspected using:

```bash
whoami
id
hostname
cat /etc/os-release
uname -a
```

Observed results:

| Parameter | Value |
|---|---|
| Hostname | `asrc-bkp-pascal` |
| Distribution | Ubuntu |
| Version | 24.04.5 LTS |
| Codename | Noble Numbat |
| Kernel | 6.8.0-147-generic |
| Architecture | x86_64 |
| Administrative account | root |

### 4.2 Network Configuration

Commands used:

```bash
ip -br addr
ip route
```

Observed interfaces:

| Interface | IPv4 address | Network |
|---|---|---|
| eth0 | 10.0.3.68/24 | 10.0.3.0/24 |
| eth1 | 172.18.0.102/16 | 172.18.0.0/16 |
| eth2 | 10.0.50.6/24 | 10.0.50.0/24 |
| lo | 127.0.0.1/8 | Loopback |

Default route:

```text
default via 172.18.0.1 dev eth1
```

### 4.3 DNS Configuration

The backup container uses Docker's embedded DNS resolver:

```text
nameserver 127.0.0.11
search online.net
options ndots:0
```

### 4.4 Resources and Storage

A detailed resource and storage inspection was not performed on the backup container.

For planning purposes, the backup container is expected to use a similar resource and storage configuration to the production container.

This remains an assumption and must not be interpreted as a verified measurement.

## 5. Production and Backup Network Connectivity

### 5.1 DNS Resolution

From the production container, the following command was executed:

```bash
getent ahostsv4 asrc-bkp-imrane
```

The hostname resolved to:

```text
10.0.50.6
10.0.50.5
```

Two IPv4 addresses were returned for the backup hostname.

The reason for this multiple-address resolution was not investigated further.

### 5.2 Network Reachability

ICMP connectivity was tested against both addresses:

```bash
ping -c 4 10.0.50.5
ping -c 4 10.0.50.6
```

Both tests completed successfully with:

- Four packets transmitted.
- Four packets received.
- Zero packet loss.

### 5.3 SSH Port Reachability

TCP port 22 was tested using:

```bash
nc -zv -w 3 10.0.50.5 22
nc -zv -w 3 10.0.50.6 22
```

Both connections succeeded.

This confirms TCP connectivity to SSH on both IP addresses. It does not independently establish that both addresses belong to the same container.

### 5.4 Routing Analysis

The route to the first backup address was inspected:

```bash
ip route get 10.0.50.5
```

Observed result:

```text
10.0.50.5 dev eth0 src 10.0.50.3
```

Communication with the first backup address uses the directly connected `10.0.50.0/24` network.

### 5.5 Network Comparison

| Network | Production | Backup |
|---|---|---|
| 10.0.50.0/24 | 10.0.50.3 | 10.0.50.6 |
| 172.18.0.0/16 | 172.18.0.101 | 172.18.0.102 |
| 10.0.3.0/24 | 10.0.3.66 | 10.0.3.68 |
| 10.0.51.0/24 | 10.0.51.3 | // |

The two containers share three directly connected IP networks.

## 6. Initial Security Observations

The initial assessment identified the following points:

1. Both servers are accessed through SSH.
2. PostgreSQL was not installed on the production server.
3. The production container has a 1 CPU equivalent quota and a 1 GiB memory limit.
4. Docker provides an embedded DNS resolver.
5. The production container exposes SSH on TCP port 22.
6. Persistent mounts are available for PostgreSQL configuration, data and logs.
7. Communication between production and backup servers is possible over the shared network.

These observations will guide the subsequent installation and hardening stages.

## 7. Limitations and Assumptions

The following limitations must be considered:

- Backup CPU, memory and storage limits were not independently measured.
- Backup PostgreSQL installation state was not verified.
- The reason for the two DNS addresses associated with the backup hostname was not established.
- The exact purpose of every network interface was not determined.
- The assessment describes the environment at the time of inspection. Infrastructure configurations may change.

Unverified assumptions must be validated before production use.

## 8. Conclusion

The initial infrastructure assessment confirms that both database containers run Ubuntu 24.04.5 LTS and have multiple network interfaces.

The production container has a confirmed CPU quota equivalent to one core and a memory limit of 1 GiB.

The production and backup environments can communicate over their shared network, and SSH is reachable on both backup IP addresses tested.

Persistent storage mounts have also been identified on the production container.

These findings establish the baseline required to proceed with PostgreSQL 18 deployment, database administration and security hardening.

## 9. Evidence

Supporting evidence is stored in:

```text
evidence/01-environment/
```

Evidence should be sanitized before publication to remove credentials, secrets, container identifiers and sensitive host infrastructure paths.