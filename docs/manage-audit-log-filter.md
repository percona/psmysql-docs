# Manage the Audit Log Filter files

Audit log files can fill disks and grow without bound unless you cap them.

Use rotation to rename the active file and start a fresh one with the original name—manually with a UDF or automatically by size.

With automatic rotation enabled, prune old files by age, total size, or both.

## Manual log rotation

[`audit_log_filter.rotate_on_size`](audit-log-filter-variables.md#audit_log_filterrotate_on_size) defaults to 1 GB. Set it to `0` to disable automatic rotation; you must rotate by hand.

Run `SELECT audit_log_rotate();` to rotate immediately. Requires `AUDIT_ADMIN`.

Starting in Percona Server for MySQL 8.4.10-10, rotation finishes immediately in `ASYNCHRONOUS` and `PERFORMANCE` strategies instead of waiting on the background flush thread. Several rotations in the same second add a numeric suffix (for example `audit_filter.20250401T120000-1.log`) so files are not overwritten.

### Failed log rotation

If a rotation cannot rename the log file or open a new one, [`audit_log_rotate()`](audit-log-filter-variables.md#audit_log_rotate) returns an error string and the component writes the failure to the error log.

Starting in Percona Server for MySQL 8.4.14-15, the component handles the failure as follows:

| Failure | Result |
| --- | --- |
| The log file cannot be renamed, no compression or encryption | The component continues to write to the same file. |
| The log file cannot be renamed, with compression or encryption | The log stays closed until the file can be renamed. |
| The new log file cannot be opened | The log stays closed until a file can be opened. |

While the log is closed, the component does not write events. Each of these events increments [`audit_log_filter_events_lost`](audit-log-filter-variables.md#audit-log-filter-status-variables), and `audit_log_filter_current_size` is 0. The lost events cannot be recovered.

The component tries to open the log again when an event arrives. The delay between attempts starts at 1 second and doubles up to 60 seconds. To retry immediately after you fix the cause, such as a full disk or wrong directory permissions, run `SELECT audit_log_rotate();`.

A rotation that [`audit_log_encryption_password_set()`](audit-log-filter-variables.md#audit_log_encryption_password_setnew_password) starts is an exception. With encryption enabled, if the old file cannot be renamed, the component opens the log for the new password and renames the old file during a later rotation.

## Pruning

Pruning runs when `audit_log_filter.max_size` or `audit_log_filter.prune_seconds` is greater than zero. The server prunes immediately when you set either variable, and again on rotation (automatic when `rotate_on_size` &gt; 0, or manual via `audit_log_rotate()`). There is no background timer — with automatic rotation disabled, schedule manual rotations or rely on the prune that runs when you set the variable.

Starting in Percona Server for MySQL 8.4.14-15:

* Pruning removes only the rotated files of the current [`audit_log_filter.file`](audit-log-filter-variables.md#audit_log_filterfile) value, with or without the compression and encryption suffixes. If you change the base name or the extension, delete the files with the earlier name yourself.

* A successful `INSTALL COMPONENT` also prunes the files if a non-zero `audit_log_filter.max_size` or `audit_log_filter.prune_seconds` value was saved with `SET PERSIST`. Values from the command line or an option file do not start pruning during installation. If both variables are persisted, the one persisted last applies.

If pruning is disabled, delete archived files you no longer need yourself. [`audit_log_read()`](audit-log-filter-variables.md#audit_log_read) can read renamed files only if their names still match the active naming pattern.

## Additional reading

* [Audit log filter functions, options, and variables](audit-log-filter-variables.md) — rotation, size, and pruning options
* [Audit Log Filter naming conventions](audit-log-filter-naming.md)
* [Reading Audit Log Filter files](reading-audit-log-filter-files.md)
* [Audit Log Filter compression and encryption](audit-log-filter-compression-encryption.md)
* [Audit Log Filter security](audit-log-filter-security.md)
* [Audit Log Filter overview](audit-log-filter-overview.md)
