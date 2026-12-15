> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/8.4/llms.txt).

# Extended SET VAR optimizer hint

Percona Server for MySQL extends the `SET_VAR` introduced in MySQL 8.4 effectively replacing the `SET STATEMENT ... FOR` statement. `SET_VAR` is an optimizer hint that can be applied to session variables.

Percona Server for MySQL 8.4 extends the `SET_VAR` hint to support the following:

- The `OPTIMIZE TABLE` statement
- MyISAM session variables
- Plugin or Storage Engine variables
- InnoDB Session variables
- The `ALTER TABLE` statement
- `CALL stored_proc()` statement
- The `ANALYZE TABLE` statement
- The `CHECK TABLE` statement
- The `LOAD INDEX` statement (used for MyISAM)
- The `CREATE TABLE` statement

Percona Server for MySQL also supports setting the following variables by using `SET_VAR`:

- `block_encryption_mode`
- `default_week_format`
- `histogram_generation_max_mem_size`
- `innodb_ft_enable_stopword`
- `innodb_ft_user_stopword_table`
- `innodb_lock_wait_timeout`
- `innodb_tmpdir`
- `myisam_sort_buffer_size`
- `myisam_stats_method`
- `preload_buffer_size` (MyISAM only)

You can also use `SET_VAR` with the session variables of the MyRocks storage engine. For example, `rocksdb_lock_wait_timeout`. For the variables, see [MyRocks server variables](https://docs.percona.com/percona-server/8.4/myrocks-server-variables.md).
