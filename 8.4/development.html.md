> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/8.4/llms.txt).

# Development of Percona Server for MySQL

Percona Server for MySQL is an open source project. It provides a distribution of the MySQL server with improved performance, scalability, and diagnostics.

## Submit changes

### Overview

Percona uses the following tools:

- [Git](https://git-scm.com) for source control
- [GitHub](https://github.com/percona) for code hosting
- [Jira](https://perconadev.atlassian.net/) for release management

Percona changes the software to implement features and to fix bugs. Developers propose code as pull requests on GitHub.

Percona Server for MySQL has one release series for each supported MySQL version: `8.0`, `8.4`, and `9.7`. Propose your change for the series that you use. Percona developers port or backport the change to other series when it applies.

### Make a change

The following steps describe the workflow for the `percona/percona-server` repository:

1. Create a Jira issue that describes the bug or feature.
1. Fork the [`percona/percona-server`](https://github.com/percona/percona-server) repository on GitHub and clone the fork.
1. Check out the branch of your release series.
1. Create a branch for your change. Name the branch `PS-<issue-number>-<base-version>-<short-description>`, for example, `PS-9876-8.4-bug_in_some_module`.
1. Make and test your changes locally.
1. Push the branch to your fork.
1. Open a pull request against the `percona/percona-server` repository.
1. Respond to the code review.
1. Percona merges the pull request after the review is accepted.

For build instructions, testing, and pull request requirements, see the [Contributing Guide](https://github.com/percona/percona-server/blob/8.4/CONTRIBUTING.md) .
