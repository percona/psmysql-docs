# Reserved keywords

Percona Server for MySQL adds keywords to the [MySQL keyword list :octicons-link-external-16:](https://dev.mysql.com/doc/refman/9.7/en/keywords.html). One of them is reserved. The other keywords are not reserved.

Reserved keywords have a special meaning in SQL syntax. Do not use them as unquoted identifiers. To use a reserved keyword as an identifier, enclose it in backticks (`` ` ``).

## Reserved keywords specific to Percona Server for MySQL

The following table lists the reserved keywords specific to Percona Server for MySQL and the version in which each keyword became reserved. A blank Version added entry indicates that the keyword is reserved in all Percona Server for MySQL 9.7 releases.

| Reserved keyword         | Version added |
| ------------------------ | ------------- |
| `PERCONA_SEQUENCE_TABLE` |               |

## Non-reserved keywords specific to Percona Server for MySQL

The following keywords are not reserved. You can use them as unquoted identifiers:

* `CLIENT_STATISTICS`

* `COMPRESSION_DICTIONARY`

* `EFFECTIVE`

* `INDEX_STATISTICS`

* `TABLE_STATISTICS`

* `THREAD_STATISTICS`

* `USER_STATISTICS`
