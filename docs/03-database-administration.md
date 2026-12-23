# PostgreSQL 18 Database Administration

## 1. Overview

This document describes the initial database administration environment following the successful installation of PostgreSQL 18.7.

It covers the default database cluster, initial databases, PostgreSQL roles, configuration files, storage locations, and selected server parameters.

The purpose is to establish an administrative baseline before implementing additional database structures, roles, and security policies.

## 2. PostgreSQL Cluster Architecture

PostgreSQL was installed using the official PostgreSQL Global Development Group (PGDG) APT repository.

The installation initialized a default cluster with the following characteristics:

| Parameter | Value |
|---|---|
| PostgreSQL version | 18.7 |
| Cluster version | 18 |
| Cluster name | main |
| Port | 5432 |
| Cluster owner | postgres |
| Cluster status | online |
| Data directory | `/var/lib/postgresql/18/main` |
| Configuration directory | `/etc/postgresql/18/main` |
| Main log file | `/var/log/postgresql/postgresql-18-main.log` |

The cluster is managed through the PostgreSQL cluster utilities provided by the Ubuntu/Debian packaging system.

The following command was used to inspect its status:

```bash
pg_lsclusters
```

## 3. Database Inventory

The initial PostgreSQL installation contained three databases.

The database inventory was obtained using:

```sql
\l
```

The following databases were identified:

| Database | Owner | Encoding | Locale provider |
|---|---|---|---|
| postgres | postgres | UTF8 | libc |
| template0 | postgres | UTF8 | libc |
| template1 | postgres | UTF8 | libc |

The databases use the following locale configuration:

| Parameter | Value |
|---|---|
| Collation (`Collate`) | fr_FR.UTF-8 |
| Character classification (`Ctype`) | fr_FR.UTF-8 |

### 3.1 Default Database

The `postgres` database is the default administrative database available after installation.

It provides a database context for administrative connections and SQL operations.

### 3.2 Template Databases

PostgreSQL provides two template databases:

- `template0`: an unmodified template intended for creating databases with alternative settings.
- `template1`: the default template used when creating new databases.

No application-specific database had been created at the time of this initial inventory.

## 4. PostgreSQL Role Inventory

The initial role inventory was obtained using:

```sql
\du
```

Only one PostgreSQL role was identified:

| Role | Superuser | Create role | Create DB | Replication | Bypass RLS |
|---|---|---|---|---|---|
| postgres | Yes | Yes | Yes | Yes | Yes |

The `postgres` role is the initial administrative superuser.

Its privileges allow it to manage database objects, create roles and databases, manage replication privileges, and bypass row-level security policies.

No application-specific roles or dedicated administrative roles were present in the initial inventory.

## 5. PostgreSQL Configuration Files

The active configuration file locations were retrieved through SQL queries.

### 5.1 Main Configuration File

The active configuration file is:

```text
/etc/postgresql/18/main/postgresql.conf
```

It contains the main server configuration parameters, including network, SSL, connection, and logging settings.

### 5.2 Client Authentication Configuration

The active authentication configuration file is:

```text
/etc/postgresql/18/main/pg_hba.conf
```

This file defines the connection types, databases, PostgreSQL users, client addresses, and authentication methods permitted by the server.

Its initial configuration is examined in detail in `04-access-security.md`.

### 5.3 Data Directory

The PostgreSQL data directory is:

```text
/var/lib/postgresql/18/main
```

It contains the initialized database cluster and its associated data files.

### 5.4 Log Directory

The effective `log_directory` parameter was:

```text
log
```

This is a relative directory setting. Its relationship with the PostgreSQL data directory and the actual cluster log destination must be considered separately.

The observed main log file was:

```text
/var/log/postgresql/postgresql-18-main.log
```

## 6. Initial Server Parameters

Selected configuration parameters were inspected using SQL `SHOW` statements.

| Parameter | Initial value |
|---|---|
| `listen_addresses` | localhost |
| `port` | 5432 |
| `max_connections` | 100 |
| `ssl` | on |
| `logging_collector` | off |
| `log_destination` | stderr |
| `log_directory` | log |
| `log_filename` | postgresql-%Y-%m-%d_%H%M%S.log |
| `log_connections` | Empty string |
| `log_disconnections` | off |

These values represent the observed initial configuration, not a final production configuration.

### 6.1 Connection Management

The `max_connections` parameter was set to 100.

This defines the configured maximum number of concurrent connections accepted by the PostgreSQL server, subject to the applicable resource and operational constraints.

### 6.2 Network Configuration

The `listen_addresses` parameter was set to `localhost`.

Consequently, PostgreSQL initially accepted TCP connections only through the local loopback interfaces.

The network exposure and authentication implications are documented in the access security section.

### 6.3 SSL Configuration

SSL was enabled through:

```text
ssl = on
```

The initial certificate and private key paths were identified as:

```text
/etc/ssl/certs/ssl-cert-snakeoil.pem
/etc/ssl/private/ssl-cert-snakeoil.key
```

The certificate was identified as a self-signed system-generated certificate.

Its suitability for a production deployment was not established during the initial administration phase.

## 7. Administrative Access

Administrative SQL commands were executed using the PostgreSQL operating system account.

Example:

```bash
su - postgres -c "psql -c 'SELECT version();'"
```

This method allowed local administrative access without requiring a PostgreSQL password for the operating system account mapping.

The initial local authentication configuration used the `peer` method for Unix-domain socket connections.

The distinction between operating system authentication and PostgreSQL role authentication is addressed in the access security documentation.

## 8. Initial Administration Assessment

The initial database administration assessment established the following:

- PostgreSQL 18.7 was operational.
- The default cluster `18/main` was online.
- Three default databases were present.
- The only identified PostgreSQL role was `postgres`.
- The database cluster used UTF-8 encoding.
- The database locale was `fr_FR.UTF-8`.
- The main configuration and authentication files were identified.
- The initial server parameters were collected.
- No application-specific database or role was identified.

This baseline provides a reference for subsequent database administration and security hardening activities.

## 9. Evidence

Supporting evidence is organized in:

```text
evidence/
└── 03-administration/
```

Recommended evidence includes:

- PostgreSQL cluster status.
- Database inventory using `\l`.
- Role inventory using `\du`.
- Active configuration file paths.
- Initial server parameter values.

---

**Administration baseline: Documented**

**PostgreSQL version: 18.7**