# Block statements with an audit log filter

The Audit Log Filter can do more than observe. An `abort` item inside an `event` block prevents matching statements from executing. Blocked statements are recorded in the server error log (not the audit log), and the client sees the following error:

```none
ERROR 3164 (HY000): Statement was aborted by an audit log filter.
```

Use blocking to enforce policy at the SQL layer — for example, to stop writes against a sensitive table from any application path, independently of GRANTs.

For background on how filters are authored, see [Write audit_log_filter definitions](write-filter-definitions.md). This page assumes you already have a working filter JSON and want to add blocking.

!!! warning

    You can lock yourself out. If an `abort` rule matches a statement your own account runs, the statement fails. The `AUDIT_ABORT_EXEMPT` privilege bypasses `abort` conditions and lets you recover from a misconfiguration. The component grants `AUDIT_ABORT_EXEMPT` automatically to `SYSTEM_USER` accounts. Keep at least one such account available.

## Syntax

`abort` lives inside an `event` block and can be:

* A Boolean — `true` aborts every matching event that the server can abort (see [Events that are not aborted](#events-that-are-not-aborted)); `false` is a no-op.
* A condition — built from `field`, `and`, `or`, `not`, `variable`, or `function` items (same grammar as a `log` condition). The event is aborted when the condition evaluates to true, with the same exceptions.

```json
"event": {
  "name": [ "qualifying subclass names" ],
  "abort": condition
}
```

For the field grammar used in conditions, see [Test event field values](write-filter-definitions.md#test-event-field-values) and [Combine conditions with logical operators](write-filter-definitions.md#combine-conditions-with-logical-operators) on the authoring page.

If the condition contains a `regex` match that fails, for example because it reaches the time limit, the server aborts the statement. See [Limits and failed matches](write-filter-definitions.md#limits-and-failed-matches).

## Events that are not aborted

The server does not abort an event that satisfies an `abort` condition in the following cases:

* The account has both the `SYSTEM_USER` and `AUDIT_ABORT_EXEMPT` privileges.

* The event is one that the server cannot abort:

    * `general` events `status`, `error`, and `result`

    * `connection` event `disconnect`

    * `command` event `end`, and `command` event `start` for commands such as `Quit` and `Ping`

    * All `authentication` events

* The statement has already failed. An example is the `query` event `status_end` of a statement that ended with an error.

Starting in Percona Server for MySQL 8.4.14-15, the component writes each of these events to the audit log and applies the `print` actions of the event. The `abort` item takes precedence over the other actions of the event: the component writes the record even if a `log` condition in another `event` block is false, and the event does not activate a replacement filter.

## Example 1: Block all DML on any table

This filter blocks `insert`, `update`, and `delete` statements against every table:

```json
{
  "filter": {
    "class": {
      "name": "table_access",
      "event": {
        "name": ["insert", "update", "delete"],
        "abort": true
      }
    }
  }
}
```

Use this kind of rule on a standby or read-only replica to enforce immutability at the SQL surface, then assign it with [`audit_log_filter_set_user()`](audit-log-filter-variables.md).

## Example 2: Block DML on a specific table

Restrict the block to a single table by comparing `table_database.str` and `table_name.str`:

```json
{
  "filter": {
    "class": {
      "name": "table_access",
      "event": {
        "name": ["insert", "update", "delete"],
        "abort": {
          "and": [
            { "field": { "name": "table_database.str", "value": "finances" } },
            { "field": { "name": "table_name.str", "value": "bank_account" } }
          ]
        }
      }
    }
  }
}
```

Every attempt to write to `finances.bank_account` — regardless of which application issued it — fails with the audit abort error. The server error log records the block; the audit log file does not.

## Example 3: Block a list of tables

Use `or` to enumerate several target tables inside the same `and`:

```json
{
  "filter": {
    "class": {
      "name": "table_access",
      "event": {
        "name": ["insert", "update", "delete"],
        "abort": {
          "and": [
            { "field": { "name": "table_database.str", "value": "finances" } },
            {
              "or": [
                { "field": { "name": "table_name.str", "value": "bank_account" } },
                { "field": { "name": "table_name.str", "value": "ledger" } },
                { "field": { "name": "table_name.str", "value": "transactions" } }
              ]
            }
          ]
        }
      }
    }
  }
}
```

## Combine blocking with logging

Blocking and logging are independent. The same `event` block cannot carry both `log` and `abort`; use separate event blocks when you need both behaviors on the same class. The example below logs `read` access to `bank_account` and blocks `insert`, `update`, and `delete` against it:

```json
{
  "filter": {
    "class": {
      "name": "table_access",
      "event": [
        {
          "name": "read",
          "log": {
            "field": { "name": "table_name.str", "value": "bank_account" }
          }
        },
        {
          "name": ["insert", "update", "delete"],
          "abort": {
            "field": { "name": "table_name.str", "value": "bank_account" }
          }
        }
      ]
    }
  }
}
```

## Recovery

If an `abort` rule prevents administrators from running essential statements:

1. Connect with an account that holds `AUDIT_ABORT_EXEMPT` (typically a `SYSTEM_USER` account).
2. Replace the filter with a safer definition using [`audit_log_filter_set_filter()`](audit-log-filter-variables.md).
3. Reassign accounts with [`audit_log_filter_set_user()`](audit-log-filter-variables.md) if needed.

Test `abort` rules on a clone before applying them to production.

## See also

* [Write audit_log_filter definitions](write-filter-definitions.md) — base grammar and `log` conditions.
* [Redact audit log fields](redact-audit-log-fields.md) — hide statement text with `print` / `replace`.
* [Audit Log Filter definition fields](audit-log-filter-definition-fields.md) — valid class, event, and field names for filter JSON.
* [Audit log filter functions, options, and variables](audit-log-filter-variables.md).
