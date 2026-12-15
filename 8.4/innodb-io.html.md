> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/8.4/llms.txt).

# Improved InnoDB I/O scalability

Percona Server for MySQL supports the MySQL `innodb_flush_method` variable. Percona Server for MySQL also adds status variables that report the checkpoint age. Use these settings to tune InnoDB I/O.

## System variables

### `innodb_flush_method`

| Option         | Description                                                                                  |
| -------------- | -------------------------------------------------------------------------------------------- |
| Command-line   | Yes                                                                                          |
| Config file    | Yes                                                                                          |
| Scope          | Global                                                                                       |
| Dynamic        | No                                                                                           |
| Data type      | Enumeration                                                                                  |
| Default        | `O_DIRECT` if the platform supports `O_DIRECT`. Otherwise, `fsync`. On Windows, `unbuffered` |
| Allowed values | Linux and Unix: `fsync`, `O_DSYNC`, `littlesync`, `nosync`, `O_DIRECT`, `O_DIRECT_NO_FSYNC`  |
|                | Windows: `unbuffered`, `normal`                                                              |

The variable controls how InnoDB opens and flushes data files and redo log files. If you do not set the variable, the server writes the selected method to the error log at startup.

The following values are available on Linux and Unix:

- `fsync`: Use the `fsync()` system call to flush data files and log files. The server selects this value when the platform does not support `O_DIRECT`.
- `O_DSYNC`: Open the log files with `O_SYNC`. Use the `fsync()` system call to flush the data files. InnoDB maps `O_DSYNC` to `O_SYNC`.
- `littlesync`: Do not flush data files after a write. Flush log files after a write.
- `nosync`: Do not flush data files or log files after a write.
- `O_DIRECT`: Open the data files with `O_DIRECT` to bypass the operating system cache. Use the `fsync()` system call to flush data files and log files. The server does not use `fsync()` for the doublewrite files.
- `O_DIRECT_NO_FSYNC`: Open the data files with `O_DIRECT`. Do not call `fsync()` after a write to the data files. The server still flushes the log files. Use this value only when you are sure that the file system keeps metadata consistent without `fsync()`. Some file systems do not flush metadata for unbuffered I/O.

The following values are available on Windows:

- `unbuffered`: Use unbuffered I/O. This value is the default.
- `normal`: Use buffered I/O.

Note

On an ext4 file system, set `innodb_log_write_ahead_size` to match the write-ahead block size of the file system. This setting avoids `unaligned AIO/DIO` warnings.

For more information, see [`innodb_flush_method`](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_flush_method) in the MySQL Reference Manual.

## Status variables

The checkpoint age is the difference between the current log sequence number (LSN) and the LSN of the last checkpoint.

The `Innodb_checkpoint_age` and `Innodb_checkpoint_max_age` status variables show the current and the maximum checkpoint age. For details, see [Extended show engine InnoDB status](https://docs.percona.com/percona-server/8.4/innodb-show-status.md#innodb_checkpoint_age).

### Checkpoint lines in `SHOW ENGINE INNODB STATUS`

The `LOG` section of the `SHOW ENGINE INNODB STATUS` output includes the following lines:

| Line                        | Description                                                          |
| --------------------------- | -------------------------------------------------------------------- |
| `Last checkpoint at`        | The LSN of the last checkpoint                                       |
| `Modified age no less than` | The current LSN minus the oldest modification LSN in the buffer pool |
| `Checkpoint age`            | The current LSN minus the LSN of the last checkpoint                 |
| `Max checkpoint age`        | The maximum checkpoint age that the server allows                    |
