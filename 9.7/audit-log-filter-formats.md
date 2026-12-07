> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/9.7/llms.txt).

# Audit Log Filter file format overview

On each auditable event, the component appends a record to the log. After startup, the first record describes the server and the startup options. Later records cover connections, disconnections, executed SQL, and other audit events.

[`audit_log_filter.event_mode`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_filterevent_mode) controls which server actions become audit records. The file format does not change that selection. See the variable reference for `REDUCED` versus `FULL` and for releases before the variable existed.

When `LOAD_DATA` references files, the component does not log file contents.

Set the format with `audit_log_filter.format` at startup. The available formats follow:

| Format type                                                                            | Command                         | Description                                                                                      |
| -------------------------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------ |
| [JSONL](https://docs.percona.com/percona-server/9.7/audit-log-filter-json.md)          | `audit_log_filter.format=JSONL` | Default. One compact JSON object per line inside a wrapping array. See the JSON and JSONL topic. |
| [JSON](https://docs.percona.com/percona-server/9.7/audit-log-filter-json.md)           | `audit_log_filter.format=JSON`  | One top-level JSON array of events.                                                              |
| [XML (new style)](https://docs.percona.com/percona-server/9.7/audit-log-filter-new.md) | `audit_log_filter.format=NEW`   | XML layout.                                                                                      |

By default, JSONL logs are neither compressed nor encrypted.

When you change `audit_log_filter.format`, rename `audit_log_filter.file` as well. For example, use `audit.json` or `audit.jsonl` for JSON or JSONL. Reusing one base name obscures format changes across rotated files.

## Query text character set

Starting with Percona Server for MySQL 9.7.4-4, the component converts SQL statement text to UTF-8.

The component does not rewrite log files from earlier versions.

### Statement text in the log

The component converts SQL statement text from the client character set (`character_set_client`) to UTF-8 (`utf8mb4`).

The component converts statement text in the following log formats:

- JSON
- JSONL
- NEW XML
- Syslog output (`audit_log_filter.handler = SYSLOG`)

[`audit_log_read()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_read) returns the UTF-8 statement text.

Before 9.7.4-4, the component writes each byte as the client sends that byte.

Before 9.7.4-4, the log can contain invalid UTF-8 when a client with a non-UTF-8 character set sends non-ASCII characters.

Before 9.7.4-4, `audit_log_read()` can return that invalid UTF-8.

A `latin1` client logs the following bytes for `é` in `SELECT 'café'`:

|                    | Bytes for `é`            |
| ------------------ | ------------------------ |
| Before 9.7.4-4     | `E9` (latin1, unchanged) |
| 9.7.4-4 and higher | `C3 A9` (UTF-8)          |

### Filter comparisons

Filter conditions on the query text (`general_query.str`, `query.str`) compare the original client bytes.

For statements with a password, the filter compares the password-obfuscated statement the server selects.

The filter does not compare the raw client text.

The query length fields (`general_query.length`, `query.length`) count the bytes before conversion or replacement.

A UTF-8 filter value with `café` matches the statement from a `utf8mb4` client.

The same filter value does not match the same statement from a `latin1` client.

If another condition selects the latin1 statement, the component still logs that statement as UTF-8 `café`.

Regex conditions on the query text use the original client bytes. See [Test event field values](https://docs.percona.com/percona-server/9.7/write-filter-definitions.md#test-event-field-values).

### Characters that cannot be converted

The component replaces unconvertible input as follows:

- Malformed bytes become `?`.
- Characters without a Unicode mapping become `?`.
- Each byte of an incomplete final sequence becomes its own `?`.
- Conversion resumes after each malformed byte or unmappable character.
- The component keeps the rest of the statement.

The component does not write the event in these cases:

- The component cannot convert the query text. Examples include an unknown character set and insufficient memory.
- The component exhausts memory while the component formats or escapes the record. An example is a large converted query.

In both cases, the component counts the event in [`audit_log_filter_events_lost`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit-log-filter-status-variables).

[`audit_log_read_bookmark()`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_read_bookmark) does not advance for that event.

The component never writes the raw query bytes.

### Prepared statements

The server reports the character set active when the server generates the event.

The server does not report the character set used to parse the prepared statement.

If `character_set_client` changes after `PREPARE`, the component converts `EXECUTE` and `COM_STMT_EXECUTE` text from the wrong character set:

```sql
SET NAMES utf8mb4;
PREPARE s FROM 'SELECT "é"';
SET NAMES latin1;
EXECUTE s;   -- logged as SELECT "Ã©"
```

In a non-UTF-8 session, the server stores a `PREPARE ... FROM '<literal>'` literal as `utf8mb3`.

The component converts that literal from the wrong character set.

### Binary-labeled query text

The component validates binary-labeled query text as UTF-8.

One example is a statement the server rewrites to hide a password.

The component keeps valid sequences.

The component replaces malformed sequences with `?`.

In rewritten SQL, literal fragments in mixed encodings can still be replaced with `?`.

The component converts only SQL statement text.

### `audit_log_read()` and large records

Starting with Percona Server for MySQL 9.7.4-4, `audit_log_read()` returns a whole record larger than [`audit_log_filter.read_buffer_size`](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md#audit_log_filterread_buffer_size).

`audit_log_read()` returns that record in a batch of one record.

`audit_log_read()` does not fail on that record.

Batches after that record use `audit_log_filter.read_buffer_size`.

## Additional reading

- [Audit Log Filter overview](https://docs.percona.com/percona-server/9.7/audit-log-filter-overview.md)
- [Audit Log Filter format - JSON and JSONL](https://docs.percona.com/percona-server/9.7/audit-log-filter-json.md)
- [Audit Log Filter format - XML (new style)](https://docs.percona.com/percona-server/9.7/audit-log-filter-new.md)
- [Audit log filter functions, options, and variables](https://docs.percona.com/percona-server/9.7/audit-log-filter-variables.md) — `audit_log_filter.format` and `audit_log_filter.file`
- [Reading Audit Log Filter files](https://docs.percona.com/percona-server/9.7/reading-audit-log-filter-files.md)
- [Audit Log Filter compression and encryption](https://docs.percona.com/percona-server/9.7/audit-log-filter-compression-encryption.md)
