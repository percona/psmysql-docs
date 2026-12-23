# Percona Server for MySQL {{vers}} - Documentation

!!! note ""

    This documentation is for the latest release: Percona Server for MySQL {{release}} ([Release Notes](release-notes/{{release}}.md)).

Percona Server for MySQL is an open source drop-in replacement for MySQL. It adds performance, scalability, backup, and instrumentation features.

## New to Percona?

Answer the following questions in order to choose an installation path.

1. Are you building a High Availability (HA) cluster?

    * Yes: Use Percona Distribution for MySQL. For a multi-node HA cluster, use Percona XtraDB Cluster (PXC). Percona Distribution for MySQL includes the server or PXC plus tested versions of HAProxy, ProxySQL, Orchestrator, and XtraBackup.
    * No: Go to question 2.

2. Do you just need a drop-in replacement for MySQL?

    * Yes: Use Percona Server for MySQL. This server is lightweight and focuses on core engine performance.
    * No: Go to question 3.

3. Is your operating system (OS) a recent release?

    * Yes: Verify support on the [Percona Software and Platform Lifecycle](https://www.percona.com/services/policies/percona-software-platform-lifecycle#mysql) page. Then go to question 4.
    * No: Go to question 4.

4. Are you deploying on Kubernetes (a platform for running containerized applications)?

    * Yes: Use [Percona Operator for MySQL](https://docs.percona.com/percona-operator-for-mysql/ps/) (for Percona Server for MySQL) or [Percona Operator for MySQL based on Percona XtraDB Cluster (PXC)](https://docs.percona.com/percona-operator-for-mysql/pxc/) (for a clustered, high-availability setup). Operators automate deployment, scaling, backups, and failover on Kubernetes.

    * No: Follow the [installation guides](installation.md) to install on a server or virtual machine.

[Learn more about the differences →](ps-or-pdps.md)

## For Monitoring and Management

Percona Monitoring and Management (PMM) monitors and provides actionable performance data for MySQL variants, including Percona Server for MySQL, Percona XtraDB Cluster, Oracle MySQL Community Edition, Oracle MySQL Enterprise Edition, and MariaDB. PMM captures metrics and data for the InnoDB, XtraDB, and MyRocks storage engines, and has specialized dashboards for specific engine details.

[Get started with PMM :octicons-link-external-16:](https://docs.percona.com/percona-monitoring-and-management/3/quickstart/quickstart.html).

--8<--- "get-help-snip.md"

<div data-grid markdown><div data-banner markdown>

## :material-progress-download: Quickstart guide { .title }

Get started quickly with our Quickstart guide.

[Quickstart guide](quickstart-overview.md){ .md-button }

</div><div data-banner markdown>

### :material-progress-download: Installation guides { .title }

Find the best installation solution with our step-by-step installation instructions.

[Installation instructions](installation.md){ .md-button }

</div><div data-banner markdown>

### :material-arrow-up: Upgrade instructions { .title }

Upgrade your Percona Server for MySQL installation with our comprehensive upgrade guides.

[Upgrade instructions](upgrade.md){ .md-button }

</div><div data-banner markdown>

### :material-information-outline: Planning for MySQL 9.7 LTS? { .title }

Plan your migration to Percona Server for MySQL 9.7 LTS from APT or DNF packages.

See the [MySQL 9.7 technical migration overview](whats-new-mysql-9.md) for breaking changes, compatibility, removed items, defaults, and tuning.

</div><div data-banner markdown>

### :fontawesome-solid-gears: Audit Log Filter component { .title }

Learn about the Audit Log Filter component that allows you to monitor, log, and block a connection or query actively executed on the selected server.

[Audit Log Filter](audit-log-filter-overview.md){ .md-button}

</div><div data-banner markdown>

### :material-vector-polyline: Vector search { .title }

Learn how to run similarity searches with vector indexes. This feature is in tech preview.

[Vector search](vector-index.md){ .md-button }

</div><div data-banner markdown>

### :material-chart-timeline-variant: OpenTelemetry component { .title }

Learn how to collect and export telemetry data from the server with OpenTelemetry.

[OpenTelemetry overview](opentelemetry-overview.md){ .md-button }

</div>
</div>
