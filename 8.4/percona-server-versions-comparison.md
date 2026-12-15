> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/8.4/llms.txt).

# Compare Percona Server for MySQL 8.0 and 8.4 features

The following tables show the status of Percona features in Percona Server for MySQL 8.0 and 8.4.

## Status values

| Status        | Meaning                                        |
| ------------- | ---------------------------------------------- |
| Available     | The feature exists in the server               |
| Plugin        | The server provides the feature as a plugin    |
| Component     | The server provides the feature as a component |
| Deprecated    | The feature works and is planned for removal   |
| Not available | The server does not provide the feature        |

## Features that exist in both versions

| Feature                                                                                                             | 8.0       | 8.4       |
| ------------------------------------------------------------------------------------------------------------------- | --------- | --------- |
| [Thread pool](https://docs.percona.com/percona-server/8.4/threadpool.md)                                            | Available | Available |
| [Utility user](https://docs.percona.com/percona-server/8.4/utility-user.md)                                         | Available | Available |
| [Kill idle transactions](https://docs.percona.com/percona-server/8.4/kill-idle-trx.md)                              | Available | Available |
| [Expanded fast index creation](https://docs.percona.com/percona-server/8.4/innodb-expanded-fast-index-creation.md)  | Available | Available |
| [Enforced storage engine](https://docs.percona.com/percona-server/8.4/enforce-engine.md)                            | Available | Available |
| [Handle corrupted tables](https://docs.percona.com/percona-server/8.4/innodb-corrupt-table-action.md)               | Available | Available |
| [User statistics](https://docs.percona.com/percona-server/8.4/user-stats.md)                                        | Available | Available |
| [Extended slow query log](https://docs.percona.com/percona-server/8.4/slow-extended.md)                             | Available | Available |
| [Slow query log rotation and expiration](https://docs.percona.com/percona-server/8.4/slowlog-rotation.md)           | Available | Available |
| [Backup locks](https://docs.percona.com/percona-server/8.4/backup-locks.md)                                         | Available | Available |
| [Page cleaner and free list tuning](https://docs.percona.com/percona-server/8.4/xtradb-performance-improvements.md) | Available | Available |
| [Process list](https://docs.percona.com/percona-server/8.4/process-list.md)                                         | Available | Available |
| [Procfs plugin](https://docs.percona.com/percona-server/8.4/procfs-plugin.md)                                       | Available | Available |
| [PAM authentication plugin](https://docs.percona.com/percona-server/8.4/pam-plugin.md)                              | Plugin    | Plugin    |

## Features that changed form

| Feature                                                                                      | 8.0    | 8.4               |
| -------------------------------------------------------------------------------------------- | ------ | ----------------- |
| [Percona Toolkit UDFs](https://docs.percona.com/percona-server/8.4/udf-percona-toolkit.md)   | Plugin | Component         |
| [Audit log](https://docs.percona.com/percona-server/8.4/audit-log-plugin.md)                 | Plugin | Deprecated plugin |
| [Audit log filter](https://docs.percona.com/percona-server/8.4/audit-log-filter-overview.md) | Plugin | Component         |
| [Data masking](https://docs.percona.com/percona-server/8.4/data-masking-overview.md)         | Plugin | Component         |
| [Keyring vault](https://docs.percona.com/percona-server/8.4/use-keyring-vault-component.md)  | Plugin | Component         |

## Features that are new in 8.4

| Feature                                                                                                       | 8.0           | 8.4       |
| ------------------------------------------------------------------------------------------------------------- | ------------- | --------- |
| [JS language support](https://docs.percona.com/percona-server/8.4/js-lang-overview.md)                        | Not available | Component |
| [OpenID Connect authentication](https://docs.percona.com/percona-server/8.4/openid-connect-authentication.md) | Not available | Plugin    |

## Features that are not available

The following features appear in earlier Percona Server for MySQL releases. Neither 8.0 nor 8.4 provides them.

| Feature                                        | 8.0           | 8.4           |
| ---------------------------------------------- | ------------- | ------------- |
| XtraDB changed page tracking                   | Not available | Not available |
| Fake changes                                   | Not available | Not available |
| Atomic write support for Fusion-io devices     | Not available | Not available |
| Log archiving for XtraDB                       | Not available | Not available |
| Suppress warning messages                      | Not available | Not available |
| Restrict the number of binlog files            | Not available | Not available |
| CSV engine mode for standard-compliant parsing | Not available | Not available |

Percona Server for MySQL 8.0.30 removed XtraDB changed page tracking. Use [Percona XtraBackup page tracking](https://docs.percona.com/percona-xtrabackup/8.4/page-tracking.html) for incremental backups.

## Other reading

- [What Is New in MySQL 8.0](https://dev.mysql.com/doc/refman/8.0/en/mysql-nutshell.html)
- [What Is New in MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html)
- [Breaking and incompatible changes in 8.4](https://docs.percona.com/percona-server/8.4/8.4-breaking-changes.md)
- [Compatibility and removed items in 8.4](https://docs.percona.com/percona-server/8.4/8.4-compatibility-and-removed-items.md)
