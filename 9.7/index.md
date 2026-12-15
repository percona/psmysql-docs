> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/9.7/llms.txt).

# Percona Server for MySQL 9.7 - Documentation

This documentation is for the latest release: Percona Server for MySQL 9.7.4-4 ([Release Notes](https://docs.percona.com/percona-server/9.7/release-notes/9.7.4-4.md)).

Percona Server for MySQL is an open source drop-in replacement for MySQL. It adds performance, scalability, backup, and instrumentation features.

## New to Percona?

Answer the following questions in order to choose an installation path.

1. Are you building a High Availability (HA) cluster?

   - Yes: Use Percona Distribution for MySQL (PDPS). For a multi-node HA cluster, use Percona XtraDB Cluster (PXC). PDPS includes the server or PXC plus tested versions of HAProxy, ProxySQL, Orchestrator, and XtraBackup.
   - No: Go to question 2.

1. Do you just need a drop-in replacement for MySQL?

   - Yes: Use Percona Server for MySQL. This server is lightweight and focuses on core engine performance.

1. Is your operating system (OS) a recent release?

   - Check: Verify support on the [Percona Software and Platform Lifecycle](https://www.percona.com/services/policies/percona-software-platform-lifecycle#mysql) page.

1. Are you deploying on Kubernetes (a platform for running containerized applications)?

   - Yes: Use [Percona Operator for MySQL](https://docs.percona.com/percona-operator-for-mysql/ps/) (for Percona Server for MySQL) or [Percona Operator for MySQL based on Percona XtraDB Cluster (PXC)](https://docs.percona.com/percona-operator-for-mysql/pxc/) (for a clustered, high-availability setup). Operators automate deployment, scaling, backups, and failover on Kubernetes.
   - No: Not sure? [Learn more about the differences](https://docs.percona.com/percona-server/9.7/ps-or-pdps.md) to compare options.

[Learn more about the differences →](https://docs.percona.com/percona-server/9.7/ps-or-pdps.md)

## For Monitoring and Management

Percona Monitoring and Management (PMM) monitors and provides actionable performance data for MySQL variants, including Percona Server for MySQL, Percona XtraDB Cluster, Oracle MySQL Community Edition, Oracle MySQL Enterprise Edition, and MariaDB. PMM captures metrics and data for the InnoDB, XtraDB, and MyRocks storage engines, and has specialized dashboards for specific engine details.

[Get started with PMM](https://docs.percona.com/percona-monitoring-and-management/3/quickstart/quickstart.html) .

Review [Get help from Percona](https://docs.percona.com/percona-server/9.7/get-help.md) for ways that we can work with you.

## Quickstart guide

Get started quickly with our Quickstart guide.

[Quickstart guide](https://docs.percona.com/percona-server/9.7/quickstart-overview.md)

### Installation guides

Find the best installation solution with our step-by-step installation instructions.

[Installation instructions](https://docs.percona.com/percona-server/9.7/installation.md)

### Upgrade instructions

Upgrade your Percona Server for MySQL installation with our comprehensive upgrade guides.

[Upgrade instructions](https://docs.percona.com/percona-server/9.7/upgrade.md)

### Planning for MySQL 9.7 LTS?

Plan your migration to Percona Server for MySQL 9.7 LTS from APT or DNF packages.

See the [MySQL 9.7 technical migration overview](https://docs.percona.com/percona-server/9.7/whats-new-mysql-9.md) for breaking changes, compatibility, removed items, defaults, and tuning.

## Audit Log Filter component

Learn about the Audit Log Filter component that allows you to monitor, log, and block a connection or query actively executed on the selected server.

[Audit Log Filter](https://docs.percona.com/percona-server/9.7/audit-log-filter-overview.md)
