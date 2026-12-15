# Extended show engine InnoDB status

Percona Server for MySQL adds status variables that report values from the output of `SHOW ENGINE INNODB STATUS`. Percona Server for MySQL also adds two system variables for this output.

The `innodb_show_locks_held` variable sets the number of locks that the output shows for each *InnoDB* transaction.

## Other information

* Author / Origin: Baron Schwartz, [https://lists.mysql.com/internals/35174](https://lists.mysql.com/internals/35174)

## System variables

### `innodb_show_locks_held`

| Option       | Description |
|--------------|-------------|
| Command-line | Yes         |
| Config file  | Yes         |
| Scope        | Global      |
| Dynamic      | Yes         |
| Data type    | ULONG       |
| Default      | 10          |
| Range        | 0 - 1000    |

Specifies the number of locks held to print for each *InnoDB* transaction in
`SHOW ENGINE INNODB STATUS`.

### `innodb_print_lock_wait_timeout_info`

| Option       | Description |
|--------------|-------------|
| Command-line | Yes         |
| Config file  | Yes         |
| Scope        | Global      |
| Dynamic      | Yes         |
| Data type    | Boolean     |
| Default      | OFF         |

Makes *InnoDB* write information about all lock wait timeout errors to the
error log.

This information shows details about the failed transaction and, most
importantly, the blocking transaction. Get the query string from the
`EVENTS_STATEMENTS_CURRENT` table. Use the `PROCESSLIST_ID` field, which
corresponds to `thread_id` in the log output.

A blocking transaction often has multiple statements. Use the following query
to get the statement history of the blocking thread:

```sql
SELECT s.SQL_TEXT FROM performance_schema.events_statements_history s
INNER JOIN performance_schema.threads t ON t.THREAD_ID = s.THREAD_ID
WHERE t.PROCESSLIST_ID = %d
UNION
SELECT s.SQL_TEXT FROM performance_schema.events_statements_current s
INNER JOIN performance_schema.threads t ON t.THREAD_ID = s.THREAD_ID
WHERE t.PROCESSLIST_ID = %d;
```

The `PROCESSLIST_ID` in this example is the thread id from the error log output.

## Status variables

The status variables here contain information available in the output of `SHOW
ENGINE INNODB STATUS`, organized by the sections `SHOW ENGINE INNODB STATUS`
displays. If you are familiar with the output of `SHOW ENGINE INNODB STATUS`,
you will probably already recognize the information these variables contain.

### BACKGROUND THREAD

The following variables contain information in the `BACKGROUND THREAD`
section of the output from `SHOW ENGINE INNODB STATUS`. An example of that output is:

??? example "Expected output"

    ```{.text .no-copy}
    -----------------
    BACKGROUND THREAD
    -----------------
    srv_master_thread loops: 2 srv_active, 0 srv_shutdown, 24 srv_idle
    srv_master_thread log flush and writes: 0
    ```

*InnoDB* has a source thread which performs background tasks depending on the
server state, once per second. If the server is under workload, the source
thread runs the following: performs background table drops; performs change
buffer merge, adaptively; flushes the redo log to disk; evicts tables from the
dictionary cache if needed to satisfy its size limit; makes a checkpoint. If
the server is idle: performs background table drops, flushes and/or checkpoints
the redo log if needed due to the checkpoint age; performs change buffer merge
at full I/O capacity; evicts tables from the dictionary cache if
needed; and makes a checkpoint.

### `Innodb_background_log_sync`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the number of times the *InnoDB* source thread has written
and flushed the redo log.

### SEMAPHORES

The following variables contain information in the `SEMAPHORES` section of
the output from `SHOW ENGINE INNODB STATUS`. An example of that output is:

??? example "Expected output"

    ```{.text .no-copy}
    ----------
    SEMAPHORES
    ----------
    OS WAIT ARRAY INFO: reservation count 15
    OS WAIT ARRAY INFO: signal count 15
    RW-shared spins 0, rounds 0, OS waits 0
    RW-excl spins 0, rounds 0, OS waits 0
    RW-sx spins 0, rounds 0, OS waits 0
    Spin rounds per wait: 0.00 RW-shared, 0.00 RW-excl, 0.00 RW-sx
    ```

### INSERT BUFFER AND ADAPTIVE HASH INDEX

The following variables contain information in the `INSERT BUFFER AND ADAPTIVE
HASH INDEX` section of the output from `SHOW ENGINE INNODB STATUS`. An
example of that output is:

??? example "Expected output"

    ```{.text .no-copy}
    -------------------------------------
    INSERT BUFFER AND ADAPTIVE HASH INDEX
    -------------------------------------
    Ibuf: size 1, free list len 0, seg size 2, 0 merges
    merged operations:
     insert 0, delete mark 0, delete 0
    discarded operations:
     insert 0, delete mark 0, delete 0
    Hash table size 34679, node heap has 0 buffer(s)
    Hash table size 34679, node heap has 0 buffer(s)
    ...
    0.00 hash searches/s, 2636.40 non-hash searches/s
    ```

### `Innodb_ibuf_free_list`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the length of the free list of the change buffer.

### `Innodb_ibuf_segment_size`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the size of the change buffer segment, in pages.

### LOG

The following variables contain information in the `LOG` section of the
output from `SHOW ENGINE INNODB STATUS`. An example of that output is:

??? example "Expected output"

    ```{.text .no-copy}
    ---
    LOG
    ---
    Log capacity                 104857600
    Log capacity used            104857600
    Log sequence number          32866695
    Log buffer assigned up to    32866695
    Log buffer completed up to   32866695
    Log written up to            32866695
    Log flushed up to            32866695
    Added dirty pages up to      32866695
    Pages flushed up to          32866299
    Last checkpoint at           32866299
    Log minimum file id is       9
    Log maximum file id is       10
    Modified age no less than    396
    Checkpoint age               396
    Max checkpoint age           87417344
    637 log i/o's done, 23.59 log i/o's/second
    ```

### `Innodb_lsn_current`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the current log sequence number.

### `Innodb_lsn_flushed`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the current maximum LSN that has been written and flushed
to disk.

### `Innodb_lsn_last_checkpoint`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the LSN of the latest completed checkpoint.

### `Innodb_checkpoint_age`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the current *InnoDB* checkpoint age, which is the
difference between the current LSN and the LSN of the last completed
checkpoint.

### `Innodb_checkpoint_max_age`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the maximum checkpoint age that the server allows.

Both checkpoint variables show `0` when the server runs in read-only mode.

### BUFFER POOL AND MEMORY

The following variables contain information in the `BUFFER POOL AND MEMORY`
section of the output from `SHOW ENGINE INNODB STATUS`. An example of that
output is:

??? example "Expected output"

    ```{.text .no-copy}
    ----------------------
    BUFFER POOL AND MEMORY
    ----------------------
    Total large memory allocated 0
    Dictionary memory allocated 498578
    Buffer pool size   8191
    Buffer pool size, bytes 134201344
    Free buffers       6876
    Database pages     1315
    Old database pages 466
    Modified db pages  1
    Pending reads      0
    Pending writes: LRU 0, flush list 0, single page 0
    Pages made young 1, not young 0
    0.04 youngs/s, 0.00 non-youngs/s
    Pages read 1035, created 280, written 426
    39.43 reads/s, 10.67 creates/s, 16.23 writes/s
    Buffer pool hit rate 995 / 1000, young-making rate 0 / 1000 not 0 / 1000
    Pages read ahead 0.00/s, evicted without access 0.00/s, Random read ahead 0.00/s
    LRU len: 1315, unzip_LRU len: 0
    I/O sum[0]:cur[0], unzip sum[0]:cur[0]
    ```

### `Innodb_buffer_pool_pages_LRU_flushed`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the total number of buffer pool pages which have been
flushed from the LRU list, i.e., too old pages which had to be flushed in
order to make buffer pool room to read in new data pages.

### `Innodb_buffer_pool_pages_made_not_young`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the number of times a buffer pool page was not marked as
accessed recently in the LRU list because of innodb_old_blocks_time
variable setting.

### `Innodb_buffer_pool_pages_made_young`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the number of times a buffer pool page was moved to the
young end of the LRU list due to its access, to prevent its eviction from the
buffer pool.

### `Innodb_buffer_pool_pages_old`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the total number of buffer pool pages which are considered
to be old according to the [Making the Buffer Pool Scan Resistant manual page](https://dev.mysql.com/doc/refman/{{vers}}/en/innodb-performance-midpoint_insertion.html).

### TRANSACTIONS

The following variables contain information in the `TRANSACTIONS` section of
the output from `SHOW ENGINE INNODB STATUS`. An example of that output is:

??? example "Expected output"

    ```{.text .no-copy}
    ------------
    TRANSACTIONS
    ------------
    Trx id counter 2077
    Purge done for trx's n:o < 2076 undo n:o < 0 state: running but idle
    History list length 8
    LIST OF TRANSACTIONS FOR EACH SESSION:
    ---TRANSACTION 2076, ACTIVE 3 sec
    3 lock struct(s), heap size 1128, 10 row lock(s), undo log entries 9
    MySQL thread id 17, OS thread handle 281473102229184, query id 37 localhost root User sleep
    select sleep(120)
    ```

### `Innodb_max_trx_id`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the next free transaction id number.

### `Innodb_oldest_view_low_limit_trx_id`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the highest transaction id, above which the current oldest
open read view does not see any transaction changes. Zero if there is no open
view.

### `Innodb_purge_trx_id`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the oldest transaction id whose records have not been
purged yet.

### `Innodb_purge_undo_no`

| Option    | Description |
|-----------|-------------|
| Scope     | Global      |
| Data type | Numeric     |

This variable shows the undo number of the purge limit. It is the value that follows `undo n:o <` in the `Purge done for` line of the output.

## Other reading

* [SHOW INNODB STATUS walk through :octicons-link-external-16:](https://www.percona.com/blog/show-innodb-status-walk-through/)

* [Table locks in SHOW INNODB STATUS :octicons-link-external-16:](https://www.percona.com/blog/table-locks-in-show-innodb-status/)
