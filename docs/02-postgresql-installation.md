# PostgreSQL 18 Installation

## 1. Overview

This document describes the installation and initial startup of PostgreSQL 18 on the production container.

The installation was performed on an Ubuntu 24.04.5 LTS environment using the official PostgreSQL Global Development Group (PGDG) APT repository.

The objective was to install PostgreSQL 18, initialize its default database cluster, and verify that the database server was operational.

## 2. Environment Prerequisites

The installation was performed on the following environment:

| Component | Value |
|---|---|
| Operating system | Ubuntu 24.04.5 LTS |
| Distribution codename | Noble Numbat (`noble`) |
| Architecture | amd64 |
| APT version | 2.8.3 |
| PostgreSQL major version | 18 |
| Installation source | Official PostgreSQL PGDG repository |
| Target container | Production |

Initial checks confirmed that PostgreSQL was not installed before the deployment:

- No PostgreSQL packages were detected.
- The `psql` command was unavailable.
- The `pg_lsclusters` command was unavailable.
- No PostgreSQL APT repository was configured.

## 3. PostgreSQL APT Repository Configuration

### 3.1 Installing the Repository Management Package

The `postgresql-common` package was installed to obtain the official repository configuration script.

```bash
apt update
apt install -y postgresql-common
```

### 3.2 Enabling the PGDG Repository

The official repository configuration script was executed:

```bash
/usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
```

The script identified the distribution codename as `noble-pgdg` and configured the PostgreSQL APT repository.

The repository metadata was successfully downloaded and processed.

### 3.3 Repository Configuration

The generated file was:

`/etc/apt/sources.list.d/pgdg.sources`

Its configuration was:

```text
Types: deb
URIs: https://apt.postgresql.org/pub/repos/apt
Suites: noble-pgdg
Components: main
Signed-By: /usr/share/postgresql-common/pgdg/apt.postgresql.org.gpg
```

The `Signed-By` directive associates the repository with its dedicated keyring.

### 3.4 Package Availability Verification

The following command was used to inspect the available PostgreSQL 18 package versions:

```bash
apt-cache policy postgresql-18
```

The candidate version identified during the installation was:

```text
18.7-1.pgdg24.04+5
```

The package was available from the official PGDG repository for Ubuntu 24.04.

## 4. PostgreSQL 18 Installation

The PostgreSQL server and client packages were installed explicitly:

```bash
apt install -y postgresql-18 postgresql-client-18
```

This installation provided the PostgreSQL 18 server binaries, client utilities, and Debian/Ubuntu cluster management tools.

## 5. Initial Cluster Creation

The PostgreSQL installation created the default cluster:

| Parameter | Value |
|---|---|
| Major version | 18 |
| Cluster name | main |
| Port | 5432 |
| Database owner | postgres |
| Data directory | `/var/lib/postgresql/18/main` |
| Log file | `/var/log/postgresql/postgresql-18-main.log` |

The initial cluster status was inspected using:

```bash
pg_lsclusters
```

Before starting the database server, the cluster was reported as:

```text
Ver Cluster Port Status Owner    Data directory
18  main    5432 down   postgres /var/lib/postgresql/18/main
```

This confirmed that the cluster had been initialized but was not yet running.

## 6. Starting the PostgreSQL Cluster

The environment uses a container-based architecture without systemd.

The PostgreSQL cluster was therefore started using the PostgreSQL cluster management utility:

```bash
pg_ctlcluster 18 main start
```

The cluster status was checked again:

```bash
pg_lsclusters
```

The resulting status was:

```text
Ver Cluster Port Status Owner    Data directory
18  main    5432 online  postgres
```

The cluster successfully transitioned from `down` to `online`.

## 7. Installation Validation

Several checks were performed to validate the installation.

### 7.1 Process Verification

```bash
pgrep -a postgres
```

The output showed the main PostgreSQL process and its associated background processes, including:

- Checkpointer
- Background writer
- WAL writer
- Autovacuum launcher
- Logical replication launcher
- I/O workers

### 7.2 Listening Port Verification

```bash
ss -lntp | grep ':5432'
```

The server was listening on:

```text
127.0.0.1:5432
[::1]:5432
```

At this initial stage, PostgreSQL was configured to accept TCP connections only through the local loopback interfaces.

### 7.3 Database Version Verification

The following command was used to execute a SQL query under the PostgreSQL operating system account:

```bash
su - postgres -c "psql -c 'SELECT version();'"
```

The query returned:

```text
PostgreSQL 18.7 (Ubuntu 18.7-1.pgdg24.04+5)
on x86_64-pc-linux-gnu
```

This confirmed that PostgreSQL 18.7 was installed and responding to local SQL requests.

## 8. Installation Outcome

The installation and initial startup were successful.

The following results were established:

- The official PGDG repository was configured.
- PostgreSQL 18.7 was installed.
- The default `18/main` cluster was initialized.
- The cluster was successfully started.
- PostgreSQL processes were running.
- The server was listening on TCP port 5432.
- A local SQL query successfully returned the PostgreSQL version.

The installation was completed without requiring systemd-based service management.

## 9. Initial Security Considerations

The initial network configuration restricted PostgreSQL TCP listening to localhost.

This prevented direct remote TCP connections at this stage.

The initial authentication configuration and SSL settings were examined separately and are documented in the access security documentation.

No remote database access or production workload configuration is claimed as part of this installation phase.

## 10. Evidence

Installation evidence is organized in:

```text
evidence/
└── 02-installation/
```

Recommended evidence includes:

- PGDG repository configuration.
- APT package policy showing the PostgreSQL 18 candidate.
- PostgreSQL cluster status after installation.
- PostgreSQL process verification.
- TCP listening socket verification.
- Successful SQL version query.

---

**Installation status: Completed**

**Installed version: PostgreSQL 18.7**