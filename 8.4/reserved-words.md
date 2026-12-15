> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/8.4/llms.txt).

# Reserved keywords

Percona Server for MySQL adds keywords to the [MySQL keyword list](https://dev.mysql.com/doc/refman/8.4/en/keywords.html) . Two of them are reserved. The other keywords are not reserved.

Reserved keywords have a special meaning in SQL syntax. Do not use them as unquoted identifiers. To use a reserved keyword as an identifier, enclose it in backticks (`` ` ``).

## Reserved keywords specific to Percona Server for MySQL

The following keywords are reserved in addition to the MySQL reserved keywords:

- `CLUSTERING`
- `PERCONA_SEQUENCE_TABLE`

## Non-reserved keywords specific to Percona Server for MySQL

The following keywords are not reserved. You can use them as unquoted identifiers:

- `CLIENT_STATISTICS`
- `COMPRESSION_DICTIONARY`
- `EFFECTIVE`
- `INDEX_STATISTICS`
- `SEQUENCE_TABLE` (deprecated)
- `TABLE_STATISTICS`
- `THREAD_STATISTICS`
- `USER_STATISTICS`
