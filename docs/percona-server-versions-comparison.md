# Compare Percona Server for MySQL 8.4 and {{vers}} features

The following table lists Percona features that differ between Percona Server for MySQL 8.4 and Percona Server for MySQL {{vers}}. The table omits features that have the same status in both versions.

For plugin transition steps, read [Upgrade from plugins to components](upgrade-components.md). For other changes, read [MySQL 9.7 technical migration overview](whats-new-mysql-9.md).

| Feature | Percona Server for MySQL 8.4 | Percona Server for MySQL {{vers}} |
|---|---|---|
| [Audit Log Filter](audit-log-filter-overview.md) | `component_audit_log_filter`, `format=OLD` available | `component_audit_log_filter`, `format=OLD` removed, JSONL default output format |
| [Audit log plugin](audit-log-plugin.md) | Deprecated plugin | Removed. Use `component_audit_log_filter` |
| Connection Control | `connection_control` plugin | `component_connection_control` |
| `mysql_native_password` authentication plugin | Disabled by default. Enable with `--mysql-native-password=ON` | Removed. Use `caching_sha2_password` |
| Version Tokens | `version_token` plugin | Removed |
| `SEQUENCE_TABLE()` function | Deprecated | Removed, replaced by [`PERCONA_SEQUENCE_TABLE(n)`](percona-sequence-table.md) |
| [Thread pool](threadpool.md) | Percona Server for MySQL thread pool plugin | Percona Server for MySQL thread pool plugin. The MySQL thread pool plugin is added as of 9.7.2. Percona continues to use the Percona Server for MySQL plugin |
