# 5. PostgreSQL Logging and Monitoring

## 5.1. Objective

This section documents the logging configuration and available monitoring information on the PostgreSQL 18 production server.

The assessment covers:

- PostgreSQL logging parameters.
- Log destination and file location.
- Observed server events.
- Connection logging configuration.
- Available database activity information.
- Monitoring limitations and improvement opportunities.

The objective is to establish the logging and monitoring baseline of the database server.

## 5.2. Logging Configuration

The following effective PostgreSQL parameters were inspected.

| Parameter | Observed value |
|---|---|
| `logging_collector` | `off` |
| `log_destination` | `stderr` |
| `log_directory` | `log` |
| `log_filename` | `postgresql-%Y-%m-%d_%H%M%S.log` |
| `log_connections` | Empty string |
| `log_disconnections` | `off` |

### Logging collector

The `logging_collector` parameter is set to:

```ini
logging_collector = off
```

This means PostgreSQL's internal logging collector is disabled.

PostgreSQL sends its log messages to standard error (`stderr`), rather than using its internal collector to manage log files.

### Log destination

The configured destination is:

```ini
log_destination = 'stderr'
```

### Log directory and filename

The configured values are:

```ini
log_directory = 'log'
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
```

These parameters define the directory and filename pattern that would be used by PostgreSQL's logging collector if enabled.

Because the collector is disabled, they do not establish that PostgreSQL itself is managing the observed log file through this mechanism.

## 5.3. Observed Log File

The PostgreSQL cluster log file observed on the server was:

```text
/var/log/postgresql/postgresql-18-main.log
```

The file contained server messages associated with the PostgreSQL cluster.

The observed entries included:

- PostgreSQL server startup.
- Server listening information.
- Unix socket availability.
- Server readiness to accept connections.
- Checkpoint activity.
- A failed SQL command during the initial configuration inspection.

The observed log file receives PostgreSQL standard error output through the cluster's service and packaging mechanisms.

It should not be confused with a file managed directly by the PostgreSQL internal logging collector, since `logging_collector` was observed as disabled.

## 5.4. Connection Logging

The effective connection logging parameters were:

```ini
log_connections = ''
log_disconnections = off
```

The empty value of `log_connections` indicates that the connection logging option was not explicitly enabled through a non-empty setting in the inspected configuration.

The `log_disconnections` parameter was disabled.

Consequently, the initial configuration does not establish comprehensive connection and disconnection event logging.

## 5.5. Database Activity Monitoring

PostgreSQL provides runtime activity information through its system views.

One of the relevant views is:

```sql
pg_stat_activity
```

It exposes information about database sessions, including:

- Process identifier.
- Connected database user.
- Database name.
- Application name.
- Client address.
- Session state.

Example administrative query:

```sql
SELECT
    pid,
    usename,
    datname,
    application_name,
    client_addr,
    state
FROM pg_stat_activity
ORDER BY pid;
```

This view can be used to inspect database activity at a given moment.

It is important to distinguish runtime activity monitoring from persistent event logging. The existence of `pg_stat_activity` does not mean that all session activity is permanently recorded in log files.

## 5.6. Monitoring Capabilities and Limitations

The initial assessment confirmed the availability of PostgreSQL log output and runtime activity information.

However, no dedicated external monitoring platform was demonstrated during this assessment.

The following capabilities were not independently established:

- Centralized log collection.
- Log retention and rotation policy validation.
- Automated log analysis and alerting.
- Dashboard-based database monitoring.
- Real-time alerting for suspicious database activity.
- Automated detection of authentication failures.

These capabilities should therefore be considered potential improvements rather than implemented features.

## 5.7. Security and Operational Observations

The current logging configuration provides basic server event visibility.

Nevertheless, the following improvements could be considered in a subsequent hardening phase:

1. Review and configure connection logging according to operational requirements.
2. Define an appropriate log retention policy.
3. Evaluate the PostgreSQL logging collector or an external log management mechanism.
4. Monitor authentication failures and abnormal connection patterns.
5. Establish monitoring and alerting for database availability and resource usage.
6. Protect log files against unauthorized access and modification.

Any future configuration changes should be documented separately from this initial assessment.

## 5.8. Conclusion

The PostgreSQL 18 server was observed to send log messages to `stderr`, with the cluster log available at:

```text
/var/log/postgresql/postgresql-18-main.log
```

The internal PostgreSQL logging collector was disabled, and connection/disconnection logging was not comprehensively enabled.

Runtime session information was available through PostgreSQL's monitoring views.

The initial environment therefore provides basic logging and activity inspection capabilities, but it does not demonstrate a complete centralized monitoring or alerting solution.

## 5.9. Evidence

Supporting evidence is stored in:

```text
evidence/05-logging/
```

Evidence should include the effective logging parameters, the observed cluster log file, representative log entries and database activity information.