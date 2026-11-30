> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/8.4/llms.txt).

# Audit Log Filter file format overview

On each auditable event, the component appends a record to the log. After startup, the first record describes the server and startup options; later records cover connections, disconnections, executed SQL, and more.

Which server actions become audit records depends on [`audit_log_filter.event_mode`](https://docs.percona.com/percona-server/8.4/audit-log-filter-variables.md#audit_log_filterevent_mode), not on the file format. See that variable for `REDUCED` versus `FULL` and for releases before it existed.

If `LOAD_DATA` references files, the component does not log file contents.

Set format with [`audit_log_filter.format`](https://docs.percona.com/percona-server/8.4/audit-log-filter-variables.md#audit_log_filterformat) at startup. Options:

| Format Type                                                                            | Command                         | Description                                                                                                                                                                                                                                                          |
| -------------------------------------------------------------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [XML (new style)](https://docs.percona.com/percona-server/8.4/audit-log-filter-new.md) | `audit_log_filter.format=NEW`   | New XML layout (default in Percona Server 8.4)                                                                                                                                                                                                                       |
| [XML (old style)](https://docs.percona.com/percona-server/8.4/audit-log-filter-old.md) | `audit_log_filter.format=OLD`   | Legacy XML layout. Deprecated and may be removed in a later version.                                                                                                                                                                                                 |
| [JSON](https://docs.percona.com/percona-server/8.4/audit-log-filter-json.md)           | `audit_log_filter.format=JSON`  | One top-level JSON array of events                                                                                                                                                                                                                                   |
| [JSONL](https://docs.percona.com/percona-server/8.4/audit-log-filter-json.md)          | `audit_log_filter.format=JSONL` | Added in 8.4.10-10. One compact JSON object per line inside a wrapping array. This layout is not standard JSON Lines. See [Standard JSONL and Percona JSONL](https://docs.percona.com/percona-server/8.4/audit-log-filter-json.md#standard-jsonl-and-percona-jsonl). |

By default, new-style XML logs are neither compressed nor encrypted.

When you change `audit_log_filter.format`, rename `audit_log_filter.file` as well—for example use `audit.json` or `audit.jsonl` for JSON or JSONL. Reusing one base name obscures format changes across rotated files.

## Query text character set

Starting in Percona Server for MySQL 8.4.13-13, the component converts SQL statement text to UTF-8.

The component does not rewrite log files from earlier versions.

### Statement text in the log

The component converts SQL statement text from the client character set (`character_set_client`) to UTF-8 (`utf8mb4`).

The component converts statement text in the following log formats:

- JSON
- JSONL
- NEW XML
- OLD XML
- Syslog output (`audit_log_filter.handler = SYSLOG`)

[`audit_log_read()`](https://docs.percona.com/percona-server/8.4/audit-log-filter-variables.md#audit_log_read) returns the UTF-8 statement text.

Before 8.4.13-13, the component writes each byte as the client sends that byte.

Before 8.4.13-13, the log can contain invalid UTF-8 when a client with a non-UTF-8 character set sends non-ASCII characters.

Before 8.4.13-13, `audit_log_read()` can return a `utf8mb4` result with invalid bytes when a client with a non-UTF-8 character set sends non-ASCII characters.

A `latin1` client logs the following bytes for `é` in `SELECT 'café'`:

|                                                       | Bytes for `é`            |
| ----------------------------------------------------- | ------------------------ |
| Before 8.4.13-13                                      | `E9` (latin1, unchanged) |
| 8.4.13-13 and later, and MySQL Enterprise Audit 8.4.7 | `C3 A9` (UTF-8)          |

### Filter comparisons

Filter conditions on the query text (`general_query.str`, `query.str`) compare the original client bytes.

For statements with a password, the filter compares the password-obfuscated statement the server selects, not the raw client text.

The query length fields (`general_query.length`, `query.length`) count the bytes before conversion or replacement.

A UTF-8 filter value with `café` matches the statement from a `utf8mb4` client.

The same filter value does not match the same statement from a `latin1` client.

If another condition selects the latin1 statement, the component still logs it as UTF-8 `café`.

Regex conditions on the query text use the original client bytes. See [Regular expression field conditions](https://docs.percona.com/percona-server/8.4/write-filter-definitions.md#regular-expression-field-conditions).

### Characters that cannot be converted

The component replaces unconvertible input as follows:

- Malformed bytes become `?`.
- Characters without a Unicode mapping become `?`.
- Each byte of an incomplete final sequence becomes its own `?`.
- Conversion resumes after each malformed byte or unmappable character.
- The rest of the statement is kept.

The component does not write the event in these cases:

- It cannot convert the query text. Examples include an unknown character set and insufficient memory.
- It runs out of memory while formatting or escaping the record. An example is a large converted query.

In both cases, the component counts the event in [`audit_log_filter_events_lost`](https://docs.percona.com/percona-server/8.4/audit-log-filter-variables.md#audit-log-filter-status-variables).

[`audit_log_read_bookmark()`](https://docs.percona.com/percona-server/8.4/audit-log-filter-variables.md#audit_log_read_bookmark) does not advance for that event.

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

### Differences from MySQL Enterprise Audit 8.4.7

The component and MySQL Enterprise Audit both convert query text from an ordinary client character set to UTF-8.

The component validates binary-labeled query text as UTF-8.

One example is a statement the server rewrites to hide a password.

The component keeps valid sequences.

The component replaces malformed sequences with `?`.

In rewritten SQL, literal fragments in mixed encodings can still be replaced with `?`.

MySQL Enterprise Audit 8.4.7 re-encodes each byte of binary-labeled text as a separate character.

The byte re-encode double-encodes UTF-8 user names in binary-labeled statements.

The component converts only SQL statement text.

Connection attributes and other fields keep their previous behavior. Percona Server does not add MySQL Enterprise Audit’s conversion of connection attributes.

### `audit_log_read()` and large records

Starting in 8.4.13-13, `audit_log_read()` returns a whole record larger than [`audit_log_filter.read_buffer_size`](https://docs.percona.com/percona-server/8.4/audit-log-filter-variables.md#audit_log_filterread_buffer_size).

`audit_log_read()` returns that record in a batch of one record.

`audit_log_read()` does not fail on that record.

Batches after that record use `audit_log_filter.read_buffer_size`.

## Additional reading

- [Audit Log Filter overview](https://docs.percona.com/percona-server/8.4/audit-log-filter-overview.md)
- [Audit Log Filter format - XML (new style)](https://docs.percona.com/percona-server/8.4/audit-log-filter-new.md)
- [Audit Log Filter format - XML (old style)](https://docs.percona.com/percona-server/8.4/audit-log-filter-old.md)
- [Audit Log Filter format - JSON and JSONL](https://docs.percona.com/percona-server/8.4/audit-log-filter-json.md)
- [Audit log filter functions, options, and variables](https://docs.percona.com/percona-server/8.4/audit-log-filter-variables.md) — `audit_log_filter.format`, `audit_log_filter.file`
- [Reading Audit Log Filter files](https://docs.percona.com/percona-server/8.4/reading-audit-log-filter-files.md)
- [Audit Log Filter compression and encryption](https://docs.percona.com/percona-server/8.4/audit-log-filter-compression-encryption.md)
