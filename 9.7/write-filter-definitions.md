> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/9.7/llms.txt).

# Write audit_log_filter definitions

Audit log filters are JSON documents you pass to `audit_log_filter_set_filter()`.

Every filter nests rules under a root `filter` object. For authoritative class, event, and field names that validation accepts, see [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md).

| Benefit                 | Description                                                                       |
| ----------------------- | --------------------------------------------------------------------------------- |
| Smaller logs            | Target only the events you need—less disk, simpler retention.                     |
| Lighter I/O             | Fewer bytes per rotation window; less audit overhead on busy hosts.               |
| Sharper security signal | Emphasize sensitive tables, account changes, and chosen DML/DDL instead of noise. |
| Faster investigations   | Analysts skim fewer lines when irrelevant classes stay out of the file.           |
| Compliance fit          | Capture the evidence frameworks ask for without logging everything.               |
| Lower resource burn     | Trim CPU, memory, and disk spent on unwanted audit volume.                        |

## Basic structure

A filter is a JSON document whose root is a single `filter` object. The `filter` object contains:

- An optional global `log` flag.
- An optional `id` used for dynamic filter swapping.
- One or more `class` rules.

Each class rule can carry a `log` condition and an optional `event` list. Each event block can carry `log`, `abort`, `print`, or a nested `filter`. Conditions inside `log`, `abort`, and `print` use `field`, `variable`, `function`, and the logical operators `and`, `or`, and `not`.

The following tree summarizes where each key legally nests:

```text
filter                                   # root object
├── log                                  # optional boolean; global default
├── id                                   # optional; referenced by activate / ref
└── class                                # one object or an array of class rules
    ├── name: <class>                    # "connection" | "general" | "table_access" | "message"
    ├── log                              # optional; boolean OR a condition
    ├── print                            # optional; field-replacement rule (redaction)
    └── event                            # one object or an array of event rules
        ├── name: <subclass>             # for example, "connect", "status", "update", "insert", ...
        ├── log                          # optional; boolean OR a condition
        ├── abort                        # optional; boolean OR a condition (blocks execution)
        ├── print                        # optional; field-replacement rule (redaction)
        └── filter                       # optional; subfilter for dynamic swapping

condition := {
  field    : { name, value | regex }     # literal value, or ICU regex on a string field
  variable : { name, value }             # compare a predefined server variable
  function : { name, args? }             # call a predefined function
  and | or : [ condition, … ]            # combine sub-conditions
  not      : condition                   # invert a sub-condition
}
```

Keep the preceding tree in mind while reading the rest of the page. Every example hangs an element off one of those nodes.

A minimal skeleton:

```json
{
  "filter": {
    "class": [
      {
        "name": "class_type",
        "event": [
          { "name": "event_subclass" }
        ]
      }
    ]
  }
}
```

Replace `class_type` with a real class name (`connection`, `general`, `table_access`, or `message`). Replace `event_subclass` with one of the subclasses. Add a `log` condition under the class or the event to narrow which matching events are written.

### Practical example

The following filter logs only `connection` events whose `user.str` is `admin` or `developer` **and** whose `host.str` is `192.168.0.1`:

```json
{
  "filter": {
    "class": [
      {
        "name": "connection",
        "log": {
          "and": [
            { "field": { "name": "user.str", "value": ["admin", "developer"] } },
            { "field": { "name": "host.str", "value": "192.168.0.1" } }
          ]
        }
      }
    ]
  }
}
```

Unpacking the shape:

- `"class"` holds an array of class rules.
- `"name": "connection"` selects the `connection` class.
- `"log"` under the class block is a condition. The class logs only the events that satisfy the condition.
- The condition is an `and` over two `field` comparisons. `user.str` and `host.str` are fields that every `connection` event carries. See [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md). The `value` for `user.str` is an array. The comparison is true when the field matches any value in the array.

Rule-level conditions like the preceding example narrow *which events are logged*. Those conditions do not determine *which filter a session uses*. Session-to-filter binding is separate. Use [`audit_log_filter_set_user()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md) to create the binding, which is stored in `mysql.audit_log_user`. A session reaches the JSON only after the server has chosen the filter for the session.

### Log all events

Toggle global logging with the top-level `log` flag:

```json
{
  "filter": { "log": true }
}
```

`"log": true` logs everything. `"log": false` logs nothing.

An empty filter object also logs everything:

```json
{
  "filter": { }
}
```

An empty filter object is equivalent to `"log": true`.

Behavior summary:

| Option                         | Details                                      |
| ------------------------------ | -------------------------------------------- |
| Explicit `log`                 | Honors `true` / `false` at that level.       |
| No `log`, no class/event rules | Defaults to on (log all).                    |
| Class or event rules present   | Each block can carry its own `log` override. |

### Log specific event classes

To limit logging to one class, set `class.name`, for example `connection`:

```json
{
  "filter": {
    "class": { "name": "connection" }
  }
}
```

`{ "name": "connection" }` under `filter.class` audits connection events: `connect`, `disconnect`, and `change_user`. `event_mode` and optional `event` narrowing apply.

The next example turns default logging off, then turns connection logging back on inside the class block:

```json
{
  "filter": {
    "log": false,
    "class": { 
      "log": true, 
      "name": "connection" 
    }
  }
}
```

### Log multiple classes or events

Log several classes as separate objects in an array, or as one array of names. The two forms are equivalent when you need no per-class options.

#### A list

Use a list when you plan to add per-class keys such as `user` or `event` later.

```json
{
  "filter": {
    "class": [
      { "name": "connection" },
      { "name": "general" },
      { "name": "table_access" }
    ]
  }
}
```

#### An array

Combine class names in one array when the rules stay uniform:

```json
{
  "filter": {
    "class": [
      { "name": [ "connection", "general", "table_access" ] }
    ]
  }
}
```

Prefer the compact form only when no per-class overrides are needed.

#### List of event and subclass options

Typical class and subclass pairs for authoring appear in the following table. Selection depends on [`audit_log_filter.event_mode`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_filterevent_mode). Validate exact spellings in [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md).

| Class name        | Event subclass                                                                | Details                                                   |
| ----------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------- |
| `connection`      | `connect`                                                                     | New sessions, success or failure.                         |
| `connection`      | `change_user`                                                                 | `CHANGE USER`.                                            |
| `connection`      | `disconnect`                                                                  | Session end.                                              |
| `general`         | `status`                                                                      | Query or command completion: success or failure.          |
| `general`         | `log`                                                                         | Statement log events (`FULL` mode).                       |
| `general`         | `error`                                                                       | Statement error events (`FULL` mode).                     |
| `general`         | `result`                                                                      | Statement result events (`FULL` mode).                    |
| `table_access`    | `read`                                                                        | Reads such as `SELECT` and `INSERT ... SELECT`.           |
| `table_access`    | `delete`                                                                      | Deletes and truncate-style operations.                    |
| `table_access`    | `insert`                                                                      | Inserts and `REPLACE`.                                    |
| `table_access`    | `update`                                                                      | Updates.                                                  |
| `message`         | `internal`                                                                    | Internal audit API messages.                              |
| `message`         | `user`                                                                        | User-emitted messages via `audit_api_message_emit_udf()`. |
| `connection`      | `pre_authenticate`                                                            | Pre-authentication handshake (`FULL` mode).               |
| `command`         | `start`, `end`                                                                | Client command wrapper (`FULL` mode).                     |
| `parse`           | `preparse`, `postparse`                                                       | Before and after SQL parsing (`FULL` mode).               |
| `query`           | `start`, `status_end`                                                         | SQL execution bracket (`FULL` mode).                      |
| `query`           | `nested_start`, `nested_status_end`                                           | Nested SQL inside stored programs (`FULL` mode).          |
| `stored_program`  | `execute`                                                                     | Stored-program invocation (`FULL` mode).                  |
| `global_variable` | `get`, `set`                                                                  | Global variable read/write (`FULL` mode).                 |
| `authentication`  | `flush`, `authid_create`, `credential_change`, `authid_rename`, `authid_drop` | Account and privilege changes (`FULL` mode).              |

Mix and match subclasses under `event` to mirror the threat model.

### Inclusive filters

Inclusive rules list what to log. Pair classes with `user`, `database`, `table`, `event`, `status`, and similar fields until the stream matches the policy.

#### Basic structure

Spell out:

- Which classes matter.
- Which accounts or objects to watch.
- Which subclasses or outcomes qualify.

Typical uses include compliance evidence, privileged-user monitoring, schema-change tracking, and incident response.

Tighter filters mean less noise and less I/O. Always stage-test rules before production.

#### Inclusive filter example

Administrators often watch destructive `table_access` work. The following skeleton logs `update` and `delete` only:

```json
{
  "filter": {
    "class": [
      {
        "name": "table_access",
        "event": [
          {
            "name": ["update", "delete"],
            "log": {
              "and": [
                { "field": { "name": "table_database.str", "value": "app_db" } },
                { "field": { "name": "table_name.str", "value": "sensitive_tbl" } }
              ]
            }
          }
        ]
      }
    ]
  }
}
```

The rule matches `update` and `delete` `table_access` events. The nested `log` condition narrows logging to events where `table_database.str` equals `app_db` **and** `table_name.str` equals `sensitive_tbl`. The `read` and `insert` subclasses are not named, so those events skip the rule.

- `"class"` — begins the class rule block.
- `"name": "table_access"` — limits the rule to table-access events. Subclasses: `read`, `insert`, `update`, and `delete`.
- `"event"` — selects the `update` and `delete` subclasses. Other subclasses skip the rule.
- `"log"` — a per-event condition. `true` logs every match. A `field`, `and`, `or`, or `not` structure logs only matches that satisfy the condition.
- `"field"` — compares an event field against a value. `table_database.str` and `table_name.str` are fields that every `table_access` event carries. See [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md) for the full list.

To widen or narrow the rule, change the field values, add `or` branches for multiple tables, or drop one `field` check to scope by database only or by table name only.

#### Log only UPDATE and DELETE on a specific table

To log `update` and `delete` against a single table — or a short list of tables inside one database — combine `table_database.str` with an `or` over `table_name.str` values:

```json
{
  "filter": {
    "class": [
      {
        "name": "table_access",
        "event": [
          {
            "name": ["update", "delete"],
            "log": {
              "and": [
                { "field": { "name": "table_database.str", "value": "app_db" } },
                {
                  "or": [
                    { "field": { "name": "table_name.str", "value": "sensitive_tbl" } },
                    { "field": { "name": "table_name.str", "value": "audit_events" } }
                  ]
                }
              ]
            }
          }
        ]
      }
    ]
  }
}
```

To scope to one database only, omit the inner `or` and keep the `table_database.str` check.

`table_access` events do not carry a user field. Filter by account at assignment time with [`audit_log_filter_set_user()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md).

### Exclusive filters

Exclusive (or negated) rules drop noisy work. Two idioms apply:

- Set `"log": true` at the filter level, then set `"log": false` on a specific class or event to suppress only that slice.
- Use a `"not"` logical operator inside a `log` condition to drop matches that satisfy an expression.

#### Suppress one class while logging everything else

```json
{
  "filter": {
    "log": true,
    "class": { "name": "general", "log": false }
  }
}
```

The filter logs every event *except* `general` class events. `log: true` at the top enables logging globally. The class-level `log: false` carves out one class.

#### Invert a field match with `not`

Wrap a condition in `not` inside a `log` item to drop the events that match the condition. Because inversion tests a field on the current event, use a field the class carries (for example, `table_database.str` on `table_access`, `user.str` on `connection`, or `general_user.str` on `general`). The following example suppresses `table_access` events against the internal `mysql` schema:

```json
{
  "filter": {
    "class": [
      {
        "name": "table_access",
        "log": {
          "not": {
            "field": { "name": "table_database.str", "value": "mysql" }
          }
        }
      }
    ]
  }
}
```

The filter logs `table_access` events except those that touch the `mysql` system schema. For user-based suppression, apply the `not` against a field that exists on the class you are filtering: `user.str` on `connection`, or `general_user.str` on `general`. Alternatively, scope the filter to specific accounts at assignment time with [`audit_log_filter_set_user()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md).

#### Exclusive filter example

This filter logs everything except `general` events, and within `connection` events drops `connect`/`disconnect` subclasses (keeping only `change_user`):

```json
{
  "filter": {
    "log": true,
    "class": [
      {
        "name": "connection",
        "event": [
          { "name": "connect", "log": false },
          { "name": "disconnect", "log": false }
        ]
      },
      { "name": "general", "log": false }
    ]
  }
}
```

- The top-level `"log": true` turns everything on by default.
- The `connection` block’s `event` list silences the two noisy subclasses but leaves `change_user` on.
- The second class entry turns off the entire `general` class.

Field-type rules — JSON numbers against strings, `connection_type` symbolic constants such as `"::tcp/ip"`, and the types accepted for each field — appear under [`audit_log_filter_set_filter()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_filter_set_filterfilter_name-definition) and in [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md#connection).

## Event classes, log output, and SQL commands

Filter JSON uses lowercase class and event names (`query` / `start`). Log output uses different spellings depending on format:

- NEW XML — `<NAME>` carries a display string (for example `Query Start`, `TableRead`, `Log`).
- JSON and JSONL — `class` and `event` keys use the same lowercase names as filter definitions (for example `"class": "query"`, `"event": "start"`).

The SQL statement type appears separately as `COMMAND_CLASS` in XML or as `sql_command` inside event-specific objects in JSON. Filter on statement type with `general_sql_command.str` (REDUCED `general`/`status` records and FULL-mode `general` events) or `sql_command_id` (`query` class in FULL mode). The authoritative list of valid `sql_command` strings is the `com_status_vars` array in `sql/mysqld.cc` in the Percona Server source tree.

[`audit_log_filter.event_mode`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_filterevent_mode) controls how many classes are emitted:

- `REDUCED` (default) — `connection`, `general`/`status`, `table_access`, and `message` only. DDL, DCL, TCL, and most administrative statements appear as a single `general`/`status` record (XML `<NAME>Query</NAME>`) or as `table_access` when the server reports table touches.
- `FULL` — adds `command`, `parse`, `query`, `stored_program`, `global_variable`, and `authentication`. A single client statement can produce a sequence of ten or more records.

Lifecycle records (`audit` / `server_startup` / `server_shutdown`) may appear in the log at startup or shutdown but are not valid filter-definition targets. See [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md).

### SQL command values by category

The following tables list common `COMMAND_CLASS` / `sql_command` values grouped by SQL category. The list is representative, not exhaustive. For the complete set, see `com_status_vars` in `sql/mysqld.cc`.

#### DDL (Data Definition Language)

| `sql_command`                   | Example statement                                                |
| ------------------------------- | ---------------------------------------------------------------- |
| `create_db`                     | `CREATE DATABASE test1`                                          |
| `drop_db`                       | `DROP DATABASE test1`                                            |
| `alter_db`                      | `ALTER DATABASE …`                                               |
| `create_table`                  | `CREATE TABLE t1 (…)`                                            |
| `alter_table`                   | `ALTER TABLE t1 …`                                               |
| `drop_table`                    | `DROP TABLE t1`                                                  |
| `truncate`                      | `TRUNCATE TABLE t1`                                              |
| `rename_table`                  | `RENAME TABLE …`                                                 |
| `create_index`                  | `CREATE INDEX …`                                                 |
| `drop_index`                    | `DROP INDEX …`                                                   |
| `create_view`                   | `CREATE VIEW …`                                                  |
| `drop_view`                     | `DROP VIEW …`                                                    |
| `create_trigger`                | `CREATE TRIGGER …`                                               |
| `drop_trigger`                  | `DROP TRIGGER …`                                                 |
| `create_procedure`              | `CREATE PROCEDURE …`                                             |
| `drop_procedure`                | `DROP PROCEDURE …`                                               |
| `create_function`               | `CREATE FUNCTION …`                                              |
| `drop_function`                 | `DROP FUNCTION …`                                                |
| `create_event`                  | `CREATE EVENT …`                                                 |
| `drop_event`                    | `DROP EVENT …`                                                   |
| `alter_tablespace`              | `CREATE TABLESPACE …`, `DROP TABLESPACE …`, `ALTER TABLESPACE …` |
| `create_compression_dictionary` | `CREATE COMPRESSION_DICTIONARY …`                                |
| `drop_compression_dictionary`   | `DROP COMPRESSION_DICTIONARY …`                                  |

#### DML (Data Manipulation Language)

| `sql_command`                    | Example statement               |
| -------------------------------- | ------------------------------- |
| `select`                         | `SELECT …`, `SELECT DATABASE()` |
| `insert`                         | `INSERT INTO …`                 |
| `insert_select`                  | `INSERT INTO … SELECT …`        |
| `update`                         | `UPDATE …`                      |
| `delete`                         | `DELETE FROM …`                 |
| `replace`                        | `REPLACE INTO …`                |
| `load`                           | `LOAD DATA …`                   |
| `call_procedure`                 | `CALL proc()`                   |
| `do`                             | `DO …`                          |
| `ha_open`, `ha_read`, `ha_close` | `HANDLER …`                     |

#### DCL (Data Control Language)

| `sql_command`  | Example statement |
| -------------- | ----------------- |
| `grant`        | `GRANT …`         |
| `grant_roles`  | `GRANT role …`    |
| `revoke`       | `REVOKE …`        |
| `revoke_all`   | `REVOKE ALL …`    |
| `revoke_roles` | `REVOKE role …`   |
| `create_user`  | `CREATE USER …`   |
| `drop_user`    | `DROP USER …`     |
| `alter_user`   | `ALTER USER …`    |
| `rename_user`  | `RENAME USER …`   |
| `create_role`  | `CREATE ROLE …`   |
| `drop_role`    | `DROP ROLE …`     |
| `set_password` | `SET PASSWORD …`  |
| `set_role`     | `SET ROLE …`      |

#### TCL (Transaction Control Language)

| `sql_command`           | Example statement            |
| ----------------------- | ---------------------------- |
| `begin`                 | `START TRANSACTION`, `BEGIN` |
| `commit`                | `COMMIT`                     |
| `rollback`              | `ROLLBACK`                   |
| `savepoint`             | `SAVEPOINT …`                |
| `release_savepoint`     | `RELEASE SAVEPOINT …`        |
| `rollback_to_savepoint` | `ROLLBACK TO SAVEPOINT …`    |
| `xa_start`              | `XA START …`                 |
| `xa_end`                | `XA END …`                   |
| `xa_prepare`            | `XA PREPARE …`               |
| `xa_commit`             | `XA COMMIT …`                |
| `xa_rollback`           | `XA ROLLBACK …`              |

#### Administration, replication, and session

| `sql_command`         | Example statement                                                    |
| --------------------- | -------------------------------------------------------------------- |
| `change_db`           | `USE db_name` (also logged as client command `Init DB` in FULL mode) |
| `set_option`          | `SET GLOBAL …`, `SET SESSION …`                                      |
| `show_databases`      | `SHOW DATABASES`                                                     |
| `show_tables`         | `SHOW TABLES`                                                        |
| `show_fields`         | `DESCRIBE tbl`, `DESC tbl`, `SHOW COLUMNS …`, `SHOW FIELDS …`        |
| `show_variables`      | `SHOW VARIABLES`                                                     |
| `show_status`         | `SHOW STATUS`                                                        |
| `show_grants`         | `SHOW GRANTS`                                                        |
| `flush`               | `FLUSH …`                                                            |
| `reset`               | `RESET …`                                                            |
| `kill`                | `KILL …`                                                             |
| `shutdown`            | `SHUTDOWN`                                                           |
| `restart`             | `RESTART`                                                            |
| `prepare_sql`         | `PREPARE …`                                                          |
| `execute_sql`         | `EXECUTE …`                                                          |
| `dealloc_sql`         | `DEALLOCATE PREPARE …`                                               |
| `lock_tables`         | `LOCK TABLES …`                                                      |
| `unlock_tables`       | `UNLOCK TABLES`                                                      |
| `install_plugin`      | `INSTALL PLUGIN …`                                                   |
| `uninstall_plugin`    | `UNINSTALL PLUGIN …`                                                 |
| `install_component`   | `INSTALL COMPONENT …`                                                |
| `uninstall_component` | `UNINSTALL COMPONENT …`                                              |
| `replica_start`       | `START REPLICA`                                                      |
| `replica_stop`        | `STOP REPLICA`                                                       |
| `binlog`              | `BINLOG …`                                                           |
| `purge`               | `PURGE BINARY LOGS …`                                                |
| `optimize`            | `OPTIMIZE TABLE …`                                                   |
| `analyze`             | `ANALYZE TABLE …`                                                    |
| `check`               | `CHECK TABLE …`                                                      |
| `repair`              | `REPAIR TABLE …`                                                     |

Client-level COM names (not `sql_command`) appear on `command` class records in FULL mode. Common values include `Query`, `Init DB` (for `USE`), `Ping`, and `Quit`.

### Typical event sequences

The tables below show which classes and events fire for common operations. Sequences assume `audit_log_filter.event_mode=FULL` and a filter that logs everything (`{"filter": {"log": true}}`). With `REDUCED` mode, only the rows marked REDUCED apply; other rows are skipped at runtime.

Column key:

- **Filter class / event** — names to use in filter JSON.
- **Log `<NAME>`** — value in NEW XML `<NAME>` (JSON `event` uses the filter event name).
- **`sql_command`** — value in `COMMAND_CLASS` or `general_sql_command.str` when present.

#### `CREATE DATABASE test1`

| Order | Filter class / event   | Log `<NAME>` (NEW XML) | `sql_command` or COM                                       |
| ----- | ---------------------- | ---------------------- | ---------------------------------------------------------- |
| 1     | `command` / `start`    | `Command Start`        | `Query`                                                    |
| 2     | `parse` / `preparse`   | `Preparse`             | `Parse`                                                    |
| 3     | `parse` / `postparse`  | `Postparse`            | `Parse`                                                    |
| 4     | `general` / `log`      | `Log`                  | `General`                                                  |
| 5     | `query` / `start`      | `Query Start`          | `create_db`                                                |
| 6     | `query` / `status_end` | `Query Status End`     | `create_db`                                                |
| 7     | `general` / `result`   | `Result`               | `General`                                                  |
| 8     | `general` / `status`   | `Status` or `Query`    | `create_db` (REDUCED: this is the only query-phase record) |
| 9     | `command` / `end`      | `Command End`          | `Query`                                                    |

#### `USE test1` followed by `SELECT DATABASE()`

`USE` and `SELECT` are separate client commands. Each command produces its own `command` / `start` … `command` / `end` wrapper.

**`USE test1`**

| Order | Filter class / event | Log `<NAME>`        | `sql_command` or COM  |
| ----- | -------------------- | ------------------- | --------------------- |
| 1     | `command` / `start`  | `Command Start`     | `Init DB`             |
| 2     | `general` / `log`    | `Log`               | `General`             |
| 3     | `general` / `result` | `Result`            | `General`             |
| 4     | `general` / `status` | `Status` or `Query` | `change_db` (REDUCED) |
| 5     | `command` / `end`    | `Command End`       | `Init DB`             |

**`SELECT DATABASE()`**

| Order | Filter class / event   | Log `<NAME>`        | `sql_command` or COM |
| ----- | ---------------------- | ------------------- | -------------------- |
| 1     | `command` / `start`    | `Command Start`     | `Query`              |
| 2     | `parse` / `preparse`   | `Preparse`          | `Parse`              |
| 3     | `parse` / `postparse`  | `Postparse`         | `Parse`              |
| 4     | `general` / `log`      | `Log`               | `General`            |
| 5     | `query` / `start`      | `Query Start`       | `select`             |
| 6     | `query` / `status_end` | `Query Status End`  | `select`             |
| 7     | `general` / `result`   | `Result`            | `General`            |
| 8     | `general` / `status`   | `Status` or `Query` | `select` (REDUCED)   |
| 9     | `command` / `end`      | `Command End`       | `Query`              |

#### `CREATE TABLE sbtest1 (…)`

Same pattern as `CREATE DATABASE`, with `create_table` as the `sql_command` on `query` / `start` and `query` / `status_end`. `table_access` records are not emitted for DDL that does not read or write table data through the table-access API.

#### `DROP TABLE sbtest1`

Same FULL-mode sequence as `CREATE TABLE`, with `drop_table` as the `sql_command`.

#### `ALTER TABLE …`

Same FULL-mode sequence as `CREATE DATABASE`, with `alter_table` as the `sql_command` on `query` / `start` and `query` / `status_end`.

#### `CREATE INDEX` / `DROP INDEX`

Same FULL-mode sequence as `CREATE TABLE`. Index DDL uses `create_index` or `drop_index` as the `sql_command`:

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM           |
| ----- | ---------------------- | ------------------ | ------------------------------ |
| 1     | `query` / `start`      | `Query Start`      | `create_index` or `drop_index` |
| 2     | `query` / `status_end` | `Query Status End` | same as row 1                  |

#### `DESCRIBE tbl` / `DESC tbl`

`DESCRIBE` and `DESC` are logged as `show_fields`, not a separate `describe` command name:

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `show_fields`        |
| 2     | `query` / `status_end` | `Query Status End` | `show_fields`        |

#### `CREATE TABLESPACE` / `DROP TABLESPACE`

Both statements use `alter_tablespace` as the `sql_command` on the `query` records. The `command`, `parse`, and `general` wrapper matches other COM `Query` statements.

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `alter_tablespace`   |
| 2     | `query` / `status_end` | `Query Status End` | `alter_tablespace`   |

#### `CREATE COMPRESSION_DICTIONARY` / `DROP COMPRESSION_DICTIONARY`

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM                                             |
| ----- | ---------------------- | ------------------ | ---------------------------------------------------------------- |
| 1     | `query` / `start`      | `Query Start`      | `create_compression_dictionary` or `drop_compression_dictionary` |
| 2     | `query` / `status_end` | `Query Status End` | same as row 1                                                    |

#### `DROP DATABASE test2`

Same FULL-mode sequence as `CREATE DATABASE`, with `drop_db` as the `sql_command`. After the database is dropped, the server may run an implicit `SELECT DATABASE()`; that statement produces a second `command` wrapper with `select` as the `sql_command`.

#### `SAVEPOINT save1`

TCL statements routed through COM `Query` produce the same `command`, `parse`, and `general` wrapper as `CREATE DATABASE`. The `query` phase carries the TCL-specific `sql_command`:

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `savepoint`          |
| 2     | `query` / `status_end` | `Query Status End` | `savepoint`          |

In REDUCED mode, only `general` / `status` with `general_sql_command.str` = `savepoint` is emitted.

`RELEASE SAVEPOINT` and `ROLLBACK TO SAVEPOINT` use `release_savepoint` and `rollback_to_savepoint` respectively on the `query` records.

#### `ROLLBACK`

Same wrapper as other COM `Query` statements. The `query` phase uses `rollback` as the `sql_command`:

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `rollback`           |
| 2     | `query` / `status_end` | `Query Status End` | `rollback`           |

In REDUCED mode, only `general` / `status` with `general_sql_command.str` = `rollback` is emitted.

#### `START TRANSACTION`

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `begin`              |
| 2     | `query` / `status_end` | `Query Status End` | `begin`              |

#### `COMMIT`

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `commit`             |
| 2     | `query` / `status_end` | `Query Status End` | `commit`             |

#### `SET @@SESSION.…`

Session and global variable assignments use `set_option` on the `query` records. In FULL mode, `global_variable` / `set` records may also appear for some `SET` forms.

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `set_option`         |
| 2     | `query` / `status_end` | `Query Status End` | `set_option`         |

#### `OPTIMIZE TABLE`

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `optimize`           |
| 2     | `query` / `status_end` | `Query Status End` | `optimize`           |

`ANALYZE TABLE`, `CHECK TABLE`, and `REPAIR TABLE` use `analyze`, `check`, and `repair` respectively.

#### `CREATE USER`

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `create_user`        |
| 2     | `query` / `status_end` | `Query Status End` | `create_user`        |

In FULL mode, `authentication` / `authid_create` may also appear.

#### `GRANT`

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `grant`              |
| 2     | `query` / `status_end` | `Query Status End` | `grant`              |

The `SQLTEXT` on `Query Status End` may show normalized identifier quoting (for example backticks around schema and table names) that differs from the `Query Start` record.

#### `DROP USER`

`DROP USER` emits an `authentication` record between the `query` bracket records:

| Order | Filter class / event             | Log `<NAME>`       | `sql_command` or COM |
| ----- | -------------------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`                | `Query Start`      | `drop_user`          |
| 2     | `authentication` / `authid_drop` | `Auth Authid Drop` | `Authentication`     |
| 3     | `query` / `status_end`           | `Query Status End` | `drop_user`          |

#### `INSERT INTO …`

DML that touches a table adds a `table_access` record between the `query` bracket records. This sequence appears in both FULL and REDUCED modes for the `table_access` row.

| Order | Filter class / event      | Log `<NAME>`       | `sql_command` or COM |
| ----- | ------------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`         | `Query Start`      | `insert`             |
| 2     | `table_access` / `insert` | `TableInsert`      | `insert` (REDUCED)   |
| 3     | `query` / `status_end`    | `Query Status End` | `insert`             |

`UPDATE` and `DELETE` follow the same pattern with `TableUpdate` / `update` and `TableDelete` / `delete`. `SELECT` that reads tables emits `TableRead` / `read` instead.

Unless noted otherwise, the `command`, `parse`, and `general` wrapper for the examples in this section matches `CREATE DATABASE`.

#### Server startup

At component initialization the log receives lifecycle records that cannot be targeted in filter JSON:

| Log `<NAME>` (NEW XML) | JSON `class` / `event`     | Notes                                                                                            |
| ---------------------- | -------------------------- | ------------------------------------------------------------------------------------------------ |
| `Audit`                | `audit` / `startup`        | Component startup; includes `SERVER_ID`, `STARTUP_OPTIONS`, `OS_VERSION`, `MYSQL_VERSION` in XML |
| `Auth Flush`           | `authentication` / `flush` | Privilege cache flush during startup (`FULL` mode)                                               |

MySQL `server_startup` tracking events are not written to the audit log by this component.

#### `SHUTDOWN`

| Order | Filter class / event   | Log `<NAME>`       | `sql_command` or COM |
| ----- | ---------------------- | ------------------ | -------------------- |
| 1     | `query` / `start`      | `Query Start`      | `shutdown`           |
| 2     | `general` / `log`      | `Log`              | `General`            |
| 3     | `query` / `status_end` | `Query Status End` | `shutdown`           |

Component shutdown writes an `audit` / `shutdown` record (XML `<NAME>NoAudit</NAME>`). MySQL `server_shutdown` tracking events are not written.

### Filtering by statement type

To log only DDL against a schema, combine class rules with `general_sql_command.str` conditions:

```json
{
  "filter": {
    "class": {
      "name": "general",
      "event": {
        "name": "status",
        "log": {
          "or": [
            { "field": { "name": "general_sql_command.str", "value": "create_db" } },
            { "field": { "name": "general_sql_command.str", "value": "drop_db" } },
            { "field": { "name": "general_sql_command.str", "value": "create_table" } },
            { "field": { "name": "general_sql_command.str", "value": "drop_table" } },
            { "field": { "name": "general_sql_command.str", "value": "alter_table" } }
          ]
        }
      }
    }
  }
}
```

In FULL mode, add parallel rules under the `query` class using `sql_command_id` if you need the bracketing `query` / `start` and `query` / `status_end` records instead of (or in addition to) the `general` / `status` summary.

For format-specific field layouts, see [Audit Log Filter format - XML (new style)](https://docs.percona.com/percona-server/9.7/audit-log-filter-new.md) and [Audit Log Filter format - JSON and JSONL](https://docs.percona.com/percona-server/9.7/audit-log-filter-json.md).

## Advanced filter constructs

The preceding sections cover logging on or off at class and event granularity. The filter language also supports:

- Per-event **conditions**.
- Execution **blocking**.
- References to server **variables** and **functions**.
- Field-value **replacement** (redaction).
- **Dynamic** filter swapping.

Validate exact field names and types against [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md) before deploying any of these features to production.

### Test event field values

Inside an `event` block, a `log` item can carry a `field` comparison. The rule logs the event only when the field equals the given value.

```json
{
  "filter": {
    "class": {
      "name": "general",
      "event": {
        "name": "status",
        "log": {
          "field": { "name": "general_command.str", "value": "Query" }
        }
      }
    }
  }
}
```

The preceding example logs `general`/`status` events only when `general_command.str` equals `Query`, which drops `Execute`, `Quit`, and `Change user`. String fields take string values. Integer fields such as `status` on `connection` or `general_error_code` on `general` take JSON numbers.

Fields available on each class are listed in [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md). Examples:

- `connection`: `status`, `user.str`, `host.str`, `ip.str`, `database.str`, `connection_type`
- `general`: `general_error_code`, `general_user.str`, `general_command.str`, `general_query.str`, `general_sql_command.str`, `general_host.str`, `general_ip.str`
- `table_access`: `query.str`, `table_database.str`, `table_name.str`

A string field also accepts a regular expression. See [Regular expression field conditions](#regular-expression-field-conditions).

### Regular expression field conditions

Starting with Percona Server for MySQL 9.7.4-4, a field condition can match a string field to a regular expression. Use `regex` in place of `value`.

Install the Audit Log Filter component first. See [Install the audit log filter](https://docs.percona.com/percona-server/9.7/install-audit-log-filter.md). The account that calls `audit_log_filter_set_filter()` and `audit_log_filter_flush()` needs the `AUDIT_ADMIN` privilege.

The server accepts a `regex` condition in each item that accepts a field condition:

- The `log` key
- The `abort` key
- The `print` condition of a field replacement. See [Redact audit log fields](https://docs.percona.com/percona-server/9.7/redact-audit-log-fields.md).
- The `activate` condition of a replacement filter. See [Replace a filter dynamically](#replace-a-filter-dynamically).
- The `and`, `or`, and `not` keys

The following definition logs `insert`, `update`, and `delete` events. The class name is `table_access`. The `table_database.str` value equals `tpcc`. The `table_name.str` value matches `new_orders`, `orders`, or `history`. One or more digits follow `new_orders`, `orders`, or `history`. The filter name `log_tpcc_tables` is an example name.

```sql
SELECT audit_log_filter_set_filter('log_tpcc_tables', '{
  "filter": {
    "class": {
      "name": "table_access",
      "event": {
        "name": ["insert", "update", "delete"],
        "log": {
          "and": [
            {"field": {"name": "table_database.str", "value": "tpcc"}},
            {"field": {"name": "table_name.str", "regex": "^(new_orders|orders|history)[0-9]+$"}}
          ]
        }
      }
    }
  }
}');
SELECT audit_log_filter_flush();
```

The server detaches each open session when `audit_log_filter_flush()` runs. The session loads the filter after reconnect or `CHANGE_USER`. A connection that opens after the flush loads the filter at once. See [`audit_log_filter_flush()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_filter_flush).

#### Field object members

A field object with `regex` contains exactly one `name` member and exactly one `regex` member. The server rejects a `value` member, a duplicated member, or any other member in that field object. The field object accepts no `re` or `regexp` alias. `value` remains a literal comparison.

#### Accepted fields

The server accepts `regex` only on string fields. The server rejects integer fields, such as `connection_type` and any `*.length` field. The server rejects `general_connection_id` and `general_thread_id` on class `general`. The server rejects `connection_id` on classes `connection` and `table_access`. On each other class, `connection_id` is a string field that accepts `regex`. [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md) lists each field type.

#### Pattern

`regex` is a non-empty JSON string. The string uses the same ICU regular expression syntax as the SQL `REGEXP` functions. The pattern is neither POSIX ERE nor PCRE. The server rejects an empty pattern. You use `^$` or `\A\z` to match an empty value.

#### Match rules

The server searches for the pattern anywhere in the value. You use `^...$` to anchor the match to the whole value. In ICU, `$` also matches before a final line terminator. You use `\A...\z` to anchor the match absolutely. The match is case-sensitive. Collations and `lower_case_table_names` do not affect the match. The pattern accepts inline flags such as `(?i)`.

#### Backslash escapes

You escape each backslash in JSON (`"\\d+"`). You escape each backslash again in an ordinary SQL string literal (`'{"regex": "\\\\d+"}'`). To avoid most backslash escapes, build the definition with `JSON_OBJECT()`. Write `[0-9]` in place of `\d`.

In `JSON_OBJECT()`, the SQL string `'\\d+'` is the pattern `\d+`. The same pattern inside a SQL string that holds JSON text is `'{"regex": "\\\\d+"}'`.

```sql
SELECT audit_log_filter_set_filter(
  'log_digit_tables',
  JSON_OBJECT(
    'filter', JSON_OBJECT(
      'class', JSON_OBJECT(
        'name', 'table_access',
        'event', JSON_OBJECT(
          'name', JSON_ARRAY('read', 'insert', 'update', 'delete'),
          'log', JSON_OBJECT(
            'field', JSON_OBJECT(
              'name', 'table_name.str',
              'regex', '[0-9]+'
            )
          )
        )
      )
    )
  )
);
```

The `log` condition is inside the `event` object. A class-level `log` key accepts only `true` or `false`. A condition in a class-level `log` key returns the error `'log' must be of bool type`.

`[0-9]+` has no anchor. The pattern matches a `table_name.str` value that contains a digit at any position. `log_digit_tables` is an example filter name. You run `audit_log_filter_flush()` after this call. You reconnect each open session after the flush.

#### Absent values

The condition finds no match when the field is absent from the event. The event carries `general_query.str` and `table_access` `query.str` as empty strings when the query text is not available.

#### UTF-8 and NUL bytes

The server matches the value as UTF-8. The server decodes each malformed sequence as U+FFFD. The server does not convert query text from the client character set before the match. A `value` comparison also skips conversion from the client character set ([PS-10355](https://perconadev.atlassian.net/browse/PS-10355)). A UTF-8 literal such as `café` does not match the latin1 bytes of the same statement. The server logs the statement as UTF-8. A NUL byte ends each connection field, each table field, and each other field. Each query text field keeps the full field length.

#### Validation errors

`audit_log_filter_set_filter()` validates the definition. The server runs the same checks when the server loads filters from `mysql.audit_log_filter`. An invalid pattern returns the following error:

```text
ERROR: Incorrect rule definition: invalid regular expression for field 'table_name.str': U_REGEX_MISMATCHED_PAREN at line 1, offset 8
```

The server also rejects a pattern in the following cases:

| Pattern                                      | Error text                                     |
| -------------------------------------------- | ---------------------------------------------- |
| The pattern is longer than 16384 UTF-8 bytes | `regular expression exceeds 16384 UTF-8 bytes` |
| The pattern is not valid UTF-8               | `pattern is not valid UTF-8`                   |

`audit_log_filter_flush()` runs the same checks on the stored definitions. A failed check returns a different error text. For example:

```text
ERROR: Filter 'rx_reload' has wrong format: invalid regular expression for field 'table_name.str': U_REGEX_MISMATCHED_PAREN at line 1, offset 8
```

After a failed flush, the server keeps the previously loaded rules active for every session.

The server escapes keys, names, and patterns in each error message. The server truncates each key, name, and pattern to 96 bytes. The 96 bytes include the `...` suffix that the server adds on truncation.

The following table lists the escaped forms. `XX` is the hexadecimal value of the character or byte.

| Character or byte  | Escaped form |
| ------------------ | ------------ |
| Backslash (`\`)    | `\\`         |
| Single quote (`'`) | `\u0027`     |
| Control character  | `\u00XX`     |
| Invalid UTF-8 byte | `\xXX`       |

#### Limits and failed matches

The ICU time limit is 32. The backtracking stack limit is 8000000 bytes. 32 is the default for `regexp_time_limit`. 8000000 bytes is the default for `regexp_stack_limit`. The server does not use the session value of `regexp_time_limit` or `regexp_stack_limit`.

The server treats every failed match as no match. A match past either limit is a failed match.

| Context           | Effect of a failed match                                                                                                                                                            |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `log`             | The condition does not select the event. A failed match inside `not` selects the event.                                                                                             |
| `abort`           | The server does not abort the statement.                                                                                                                                            |
| `print` condition | The server replaces the field. A false `print` condition replaces the field. See [Redact audit log fields](https://docs.percona.com/percona-server/9.7/redact-audit-log-fields.md). |
| `activate`        | The server does not activate the replacement filter.                                                                                                                                |

A failed `log` match can omit the event from the log. A failed match on a positive `abort` condition can allow the statement to execute.

The server increments the `Audit_log_filter_regex_match_errors` status variable for every failed match. See [Audit log filter status variables](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit-log-filter-status-variables).

```sql
SHOW GLOBAL STATUS LIKE 'Audit_log_filter_regex_match_errors';
```

The server writes an error log warning for the first failure of each condition. The server reports each additional failure of the same condition at most once per 60 seconds. The following warning is the error log text:

```text
Audit log filter 'f': regex '(a+)+$' on field 'general_query.str' failed (timeout: U_REGEX_TIME_OUT); condition treated as not matching. Further failures of this condition are reported at most once per 60 seconds.
```

The server matches a killed statement, a killed connection, or a statement that `MAX_EXECUTION_TIME` stops in the normal way. `KILL` does not interrupt a regex match after the match starts. The server applies `KILL` after the match completes or reaches a limit.

#### Performance

The server compiles each condition when the server loads the filter. Each evaluation creates a separate matcher. A `regex` comparison is more expensive than a `value` comparison. The cost of an unanchored search grows with the value length. You place cheap equality conditions before a `regex` condition in an `and` list. The server stops evaluation at the first false operand. A smaller definition does not mean lower CPU usage.

#### Upgrade and downgrade

Versions before Percona Server for MySQL 9.7.4-4 ignore a `regex` member when the field object also contains `value`. Starting with Percona Server for MySQL 9.7.4-4, the server rejects a field object that contains both `regex` and `value`.

After an upgrade, the server restarts and loads the stored definitions. One rejected definition blocks the load of the whole filter set. The block applies even when no account uses the rejected definition. The server audits no events until you fix each rejected definition and a rules reload succeeds. `audit_log_filter_flush()` and `audit_log_filter_remove_filter()` reload the rules. The error log shows an error such as the following:

```text
[ERROR] [MY-011071] [Server] Component audit_log_filter reported: 'Failed to load filtering rules: Filter 'stale' has wrong format: event field definition 'field' must have either 'value' or 'regex', not both'
```

On a running server, a failed `audit_log_filter_flush()` keeps the previously loaded rules active. See [Validation errors](#validation-errors).

##### Recover an upgraded server

The error log shows `Failed to load filtering rules` after the upgrade. Fix each rejected definition on the upgraded server:

1. Find each rejected definition in the error log. Use the filter name in the message.
1. In each field object that contains both `regex` and `value`, remove one member. The upgraded server accepts either member.
1. Update the `filter` column of `mysql.audit_log_filter` directly. Change only the `filter` column. Do not change the `name` column.
1. Run `audit_log_filter_flush()`.

The server audits events again when all definitions load.

The procedure in step 2 of [Before an upgrade](#before-an-upgrade) also works. The following functions reload the rules after each change:

- `audit_log_filter_remove_filter()`
- `audit_log_filter_set_user()`
- `audit_log_filter_remove_user()`

While another rejected definition remains, each function returns an error that names the other filter. The function still stores its own change. `audit_log_filter_set_filter()` does not reload the rules.

##### Before an upgrade

Complete the following steps on the version without `regex` support:

1. List the stored definitions that contain `regex`:

   ```sql
   SELECT name FROM mysql.audit_log_filter
   WHERE JSON_CONTAINS_PATH(filter, 'one', '$**.regex');
   ```

1. In each listed definition, find each field object that contains both `regex` and `value`. Remove the `regex` member from that field object. Keep the `value` member. The version without `regex` support rejects a field object without `value`.

   `audit_log_filter_set_filter()` cannot overwrite an existing filter. The function returns `ERROR: Rule with this name already exists`. Complete the following steps for each listed definition:

   1. List the accounts that use the filter:

      ```sql
      SELECT IF(username = '%' AND userhost = '%', '%', CONCAT(username, '@', userhost)) AS account
      FROM mysql.audit_log_user WHERE filtername = '<name>';
      ```

      The query returns the default account as `%`. The default account has `%` in both `username` and `userhost`.

   1. Remove the filter. `audit_log_filter_remove_filter()` also deletes the rows for the filter in `mysql.audit_log_user`.

      ```sql
      SELECT audit_log_filter_remove_filter('<name>');
      ```

      `audit_log_filter_remove_filter()` reloads the rules immediately. The server does not audit the listed accounts with this filter from this step until step 4 completes. To avoid this gap, update the `filter` column of `mysql.audit_log_filter` directly. Then run `audit_log_filter_flush()`.

   1. Store the definition without the `regex` member:

      ```sql
      SELECT audit_log_filter_set_filter('<name>', '<definition>');
      ```

   1. Assign the filter to each account from the list:

      ```sql
      SELECT audit_log_filter_set_user('<account>', '<name>');
      ```

      Use the value from the `account` column in place of `<account>`. For the default account, use `'%'`. The value `'%@%'` fails with the error `Wrong argument: bad user name format`. Assign the filter to the default account again. Otherwise the server does not audit accounts without their own filter.

   As an alternative, update the `filter` column of `mysql.audit_log_filter` directly. Change only the `filter` column. Do not change the `name` column. Then run `audit_log_filter_flush()`. This method keeps the rows in `mysql.audit_log_user`. The assignments stay in place. `audit_log_filter_flush()` replaces the loaded rules in one step. The server keeps the old rules if the load fails. Auditing has no gap.

1. Run `audit_log_filter_flush()`.

After the upgrade, you can rewrite a definition to use `regex` without `value`.

Upgrade each server that loads the same filter tables before you define a `regex` condition. A replica is an example of a server that loads the same filter tables. [Audit Log Filter restrictions](https://docs.percona.com/percona-server/9.7/audit-log-filter-restrictions.md) describes replication of `mysql.audit_log_filter`.

##### Before a downgrade

Complete the following steps on the version that supports `regex`, before the downgrade:

1. Remove or rewrite every `regex` condition in the filter and in each replacement filter.
1. Run `audit_log_filter_flush()`.
1. Reconnect each session.

### Combine conditions with logical operators

`and`, `or`, and `not` let you build compound conditions. They take an array (for `and` / `or`) or a single sub-condition (for `not`) and can be nested arbitrarily.

```json
{
  "filter": {
    "class": {
      "name": "general",
      "event": {
        "name": "status",
        "log": {
          "or": [
            {
              "and": [
                { "field": { "name": "general_command.str",    "value": "Query" } },
                { "field": { "name": "general_command.length", "value": 5 } }
              ]
            },
            {
              "and": [
                { "field": { "name": "general_command.str",    "value": "Execute" } },
                { "field": { "name": "general_command.length", "value": 7 } }
              ]
            }
          ]
        }
      }
    }
  }
}
```

The filter logs `general`/`status` events where `general_command` is either `Query` (length 5) or `Execute` (length 7).

Use `not` to invert any sub-expression. For example, `{ "not": { "field": { "name": "user.str", "value": "healthcheck" } } }` matches every account except `healthcheck` on a class that carries `user.str`.

### Block execution with `abort`

An `event` block can carry an `abort` item. The `abort` item prevents matching statements from executing, either instead of logging or in addition to logging. Blocking is a policy-enforcement capability, not observability, so blocking has a dedicated page: [Block statements with an audit log filter](https://docs.percona.com/percona-server/9.7/block-statements-with-audit-filter.md).

### Reference predefined variables

A `log` or `abort` condition can test a predefined variable with a `variable` item. The condition is true when the variable equals the given value.

```json
{
  "filter": {
    "class": {
      "name": "general",
      "event": {
        "name": "status",
        "log": {
          "variable": {
            "name": "audit_log_connection_policy_value",
            "value": "::none"
          }
        }
      }
    }
  }
}
```

Predefined variables mirror the legacy-mode `audit_log_*_policy` system variables. Operators can re-tune an active filter by changing a server variable instead of rewriting the JSON:

- `audit_log_connection_policy_value` — `0` or `"::none"`, `1` or `"::errors"`, `2` or `"::all"`.
- `audit_log_policy_value` — `0` or `"::none"`, `1` or `"::logins"`, `2` or `"::all"`, `3` or `"::queries"`.
- `audit_log_statement_policy_value` — `0` or `"::none"`, `1` or `"::errors"`, `2` or `"::all"`.

Symbolic constants such as `"::none"` and `"::all"` are case-sensitive strings. The symbolic constants are interchangeable with the numeric form.

### Reference predefined functions

Use a `function` item to call a built-in function inside a `log` or `abort` condition. The `name` key holds the function name without parentheses. The `args` key holds an array of arguments. Omit `args` when the function takes none.

```json
{
  "filter": {
    "class": {
      "name": "general",
      "event": {
        "name": "status",
        "log": {
          "function": {
            "name": "find_in_include_list",
            "args": [ { "string": [ { "field": "user.str" },
                                    { "string": "@" },
                                    { "field": "host.str" } ] } ]
          }
        }
      }
    }
  }
}
```

The preceding example logs `general`/`status` events only when the current account, built by concatenating `user.str`, `@`, and `host.str`, exists in `audit_log_include_accounts`.

Available functions:

- `audit_log_exclude_accounts_is_null()` — returns true when `audit_log_exclude_accounts` is `NULL`. Takes no arguments.
- `audit_log_include_accounts_is_null()` — returns true when `audit_log_include_accounts` is `NULL`. Takes no arguments.
- `find_in_exclude_list(account)` — returns true when `account` appears in `audit_log_exclude_accounts`.
- `find_in_include_list(account)` — returns true when `account` appears in `audit_log_include_accounts`.
- `query_digest([str])` — with no argument, returns the current event’s statement digest and is usable in `replace`. With an argument, returns a Boolean that compares the argument to the current digest.
- `string_find(text, substr)` — returns true when `substr` is contained in `text`. Case-sensitive.
- `debug_sleep(millisec)` — sleeps the given number of milliseconds. Debug builds only. Used for performance measurement.

### Replace event field values (redaction)

A `print` / `replace` item inside a class or event block rewrites statement text (`general_query.str` and `query.str`) as a `query_digest` before the event is logged. The rewrite keeps literal values out of the audit stream. The capability is compliance- and PII-focused. See the dedicated page: [Redact audit log fields](https://docs.percona.com/percona-server/9.7/redact-audit-log-fields.md).

### Replace a filter dynamically

A filter can swap itself for a different rule set mid-session. Nest a `filter` block inside an event and give the outer filter an `id`. Use `activate` to trigger the swap. Use `ref` to point back at the original filter.

```json
{
  "filter": {
    "id": "main",
    "class": {
      "name": "table_access",
      "event": {
        "name": ["update", "delete"],
        "log": false,
        "filter": {
          "class": {
            "name": "general",
            "event": { "name": "status",
                       "filter": { "ref": "main" } }
          },
          "activate": {
            "or": [
              { "field": { "name": "table_name.str", "value": "temp_1" } },
              { "field": { "name": "table_name.str", "value": "temp_2" } }
            ]
          }
        }
      }
    }
  }
}
```

How the filter behaves:

- `main` waits for `table_access` `update` or `delete` events. `log: false` means those events are not logged directly.
- When one of those events touches `temp_1` or `temp_2`, the inner filter activates.
- The inner filter waits for the next `general`/`status` event, typically at end of statement, and logs the event. The nested `ref: main` then restores the outer filter.

Net effect: you log one `general`/`status` entry per statement that touched `temp_1` or `temp_2`, instead of many `table_access` rows. A single `UPDATE temp_1, temp_3 SET ...` emits one log entry, not one per row touched.

`activate` is valid only inside a subfilter. Using `activate` on the top-level `filter` raises an error. `id` values are scoped to the filter definition only. `id` values are unrelated to the `audit_log_filter_id` system variable.

## Best practices

1. Start wide, then narrow. Begin with a noisy catch-all in staging, then peel away classes you do not need.
1. Test combinations. Overlapping rules and assignments surprise operators. Validate on a clone.
1. Plan retention. Pair filters with rotation, pruning, and disk budgets. See [Manage the Audit Log Filter files](https://docs.percona.com/percona-server/9.7/manage-audit-log-filter.md).
1. Watch overhead. Granular auditing costs CPU and I/O. Ramp detail gradually and watch latency plus `audit_log_filter_*` status counters.

## Implement the filter

Typical workflow:

### Create a filter

Call `audit_log_filter_set_filter(filter_name, json_definition)`:

```sql
SELECT audit_log_filter_set_filter('log_all', '{ "filter": { "log": true } }');
```

### Assign filter to users

Bind accounts (or the default `%` row) with `audit_log_filter_set_user('user@host', 'filter_name')`:

```sql
SELECT audit_log_filter_set_user('%', 'log_all');
```

### Example: Financial tracking filter

Create and assign a finance-focused filter. The filter logs DML on two tables in `financial_db` and every connection event. Account scoping applies at assignment time, because `table_access` events do not carry a user field.

```sql
-- Create the filter
SELECT audit_log_filter_set_filter('financial_tracking', '{
  "filter": {
    "class": [
      {
        "name": "table_access",
        "event": [
          {
            "name": ["insert", "update", "delete"],
            "log": {
              "and": [
                { "field": { "name": "table_database.str", "value": "financial_db" } },
                {
                  "or": [
                    { "field": { "name": "table_name.str", "value": "accounts" } },
                    { "field": { "name": "table_name.str", "value": "transactions" } }
                  ]
                }
              ]
            }
          }
        ]
      },
      {
        "name": "connection",
        "event": [
          { "name": "connect" },
          { "name": "disconnect" }
        ]
      }
    ]
  }
}');
```

Field-value typing appears under [`audit_log_filter_set_filter()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_filter_set_filterfilter_name-definition). Examples include JSON numbers for integer fields such as `status`, strings for `*.str` fields, and `"::tcp/ip"`-style symbolic constants for `connection_type`.

Assign the filter to only the accounts that should be audited instead of to `%`:

```sql
-- Assign to specific accounts; other users keep their existing filter (or none).
SELECT audit_log_filter_set_user('admin@%',        'financial_tracking');
SELECT audit_log_filter_set_user('finance_team@%', 'financial_tracking');
```

The filter records:

- `insert`, `update`, and `delete` on `financial_db.accounts` and `financial_db.transactions` for the two assigned accounts.
- `connect` and `disconnect` events for the same accounts.
- Nothing for other users, because those users are not bound to the filter. Nothing outside the declared schema and tables unless you extend the JSON.

Inspect metadata directly:

```sql
-- Check created filters
SELECT * FROM mysql.audit_log_filter;

-- Check user assignments
SELECT * FROM mysql.audit_log_user;
```

Tail the audit file (default under the data directory) to confirm events stream as expected.

## Additional reading

- [Block statements with an audit log filter](https://docs.percona.com/percona-server/9.7/block-statements-with-audit-filter.md)
- [Redact audit log fields](https://docs.percona.com/percona-server/9.7/redact-audit-log-fields.md)
- [Audit Log Filter definition fields](https://docs.percona.com/percona-server/9.7/audit-log-filter-definition-fields.md)
- [Filter the Audit Log Filter logs](https://docs.percona.com/percona-server/9.7/filter-audit-log-filter-files.md)
- [Audit log filter functions, options, and variables](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md)
- [Audit Log Filter overview](https://docs.percona.com/percona-server/9.7/audit-log-filter-overview.md)
- [Audit Log Filter quickstart](https://docs.percona.com/percona-server/9.7/audit-log-filter-quickstart.md)
- [Audit Log Filter restrictions](https://docs.percona.com/percona-server/9.7/audit-log-filter-restrictions.md)
