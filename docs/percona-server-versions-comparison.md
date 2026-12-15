# Compare Percona Server for MySQL 8.0 and {{vers}} features

The following tables show the status of Percona features in Percona Server for MySQL 8.0 and {{vers}}.

## Status values

| Status | Meaning |
|---|---|
| Available | The feature exists in the server |
| Plugin | The server provides the feature as a plugin |
| Component | The server provides the feature as a component |
| Deprecated | The feature works and is planned for removal |
| Not available | The server does not provide the feature |

## Features that exist in both versions

| Feature | 8.0 | {{vers}} |
|---|---|---|
| [Thread pool](threadpool.md) | Available | Available |
| [Utility user](utility-user.md) | Available | Available |
| [Kill idle transactions](kill-idle-trx.md) | Available | Available |
| [Expanded fast index creation](innodb-expanded-fast-index-creation.md) | Available | Available |
| [Enforced storage engine](enforce-engine.md) | Available | Available |
| [Handle corrupted tables](innodb-corrupt-table-action.md) | Available | Available |
| [User statistics](user-stats.md) | Available | Available |
| [Extended slow query log](slow-extended.md) | Available | Available |
| [Slow query log rotation and expiration](slowlog-rotation.md) | Available | Available |
| [Backup locks](backup-locks.md) | Available | Available |
| [Page cleaner and free list tuning](xtradb-performance-improvements.md) | Available | Available |
| [Process list](process-list.md) | Available | Available |
| [Procfs plugin](procfs-plugin.md) | Available | Available |
| [PAM authentication plugin](pam-plugin.md) | Plugin | Plugin |

## Features that changed form

| Feature | 8.0 | {{vers}} |
|---|---|---|
| [Percona Toolkit UDFs](udf-percona-toolkit.md) | Plugin | Component |
| [Audit log](audit-log-plugin.md) | Plugin | Deprecated plugin |
| [Audit log filter](audit-log-filter-overview.md) | Plugin | Component |
| [Data masking](data-masking-overview.md) | Plugin | Component |
| [Keyring vault](use-keyring-vault-component.md) | Plugin | Component |

## Features that are new in {{vers}}

| Feature | 8.0 | {{vers}} |
|---|---|---|
| [JS language support](js-lang-overview.md) | Not available | Component |
| [OpenID Connect authentication](openid-connect-authentication.md) | Not available | Plugin |

## Features that are not available

The following features appear in earlier Percona Server for MySQL releases. Neither 8.0 nor {{vers}} provides them.

| Feature | 8.0 | {{vers}} |
|---|---|---|
| XtraDB changed page tracking | Not available | Not available |
| Fake changes | Not available | Not available |
| Atomic write support for Fusion-io devices | Not available | Not available |
| Log archiving for XtraDB | Not available | Not available |
| Suppress warning messages | Not available | Not available |
| Restrict the number of binlog files | Not available | Not available |
| CSV engine mode for standard-compliant parsing | Not available | Not available |

Percona Server for MySQL 8.0.30 removed XtraDB changed page tracking. Use [Percona XtraBackup page tracking :octicons-link-external-16:](https://docs.percona.com/percona-xtrabackup/{{vers}}/page-tracking.html) for incremental backups.

## Other reading

* [What Is New in MySQL 8.0 :octicons-link-external-16:](https://dev.mysql.com/doc/refman/8.0/en/mysql-nutshell.html)

* [What Is New in MySQL {{vers}} :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/mysql-nutshell.html)

* [Breaking and incompatible changes in {{vers}}](8.4-breaking-changes.md)

* [Compatibility and removed items in {{vers}}](8.4-compatibility-and-removed-items.md)
