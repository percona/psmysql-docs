# Upgrade procedures for {{vers}}

[Need expert guidance for your Percona Server upgrade? Percona Support is here to help :octicons-link-external-16:](https://www.percona.com/services/support).

This document provides step-by-step procedures for upgrading Percona Server for MySQL using either Percona repositories (recommended) or standalone packages.

Before beginning the upgrade process:

1. Complete the [upgrade checklist](./upgrade-checklist-8.4.md) pre-upgrade checks.
2. Create a full backup (or dump if possible) of your database.
3. Back up your database configuration file (`my.cnf`) to a safe location, then modify it as needed (for example, remove deprecated variables, update settings for {{vers}}) before stopping the server.
4. Stop the server using the appropriate command for your system:

    ```shell
    sudo systemctl stop mysql
    ```

!!! warning "Remove removed options before the first start of {{vers}}"

    The server upgrades the data dictionary first and validates the configuration afterwards. If `my.cnf` still contains an option that was removed in {{vers}} (for example, `default_authentication_plugin` or `transaction_write_set_extraction`), the first start aborts with `unknown variable ...` after the data directory has already been upgraded. The previous version can no longer start it, and only a restore from the backup goes back.

    Validate the configuration with the {{vers}} `mysqld` binary before the first start:

    ```shell
    sudo mysqld --validate-config --user=mysql
    ```

    The command does not touch the data directory. It reports `unknown variable` and exits with a non-zero code if an option is not supported. The DEB packages start the server during `apt install`, so on Debian and Ubuntu, validate the configuration on a staging host with {{vers}} installed. See the [upgrade checklist](./upgrade-checklist-8.4.md#configuration-file).

!!! warning "Critical"

    Always test the upgrade process in a non-production environment first. For detailed upgrade procedures or if you encounter any issues during this process, our [Percona Support team :octicons-link-external-16:](https://www.percona.com/services/support) is available to assist you.

## Using Percona repositories (recommended)

We recommend using the Percona repositories to upgrade your server. This method automatically handles dependencies and simplifies the upgrade process.

Find the instructions on how to enable the repositories in the following documents:

* [Percona APT Repository](./apt-repo.md)
* [Percona RPM Repository](./yum-repo.md)

=== "DEB-based distributions"

    Run the following commands as root or use the `sudo` command.

    1. Make a full backup (or dump if possible) of your database. Copy the database configuration file, `my.cnf`, to another directory as a backup. If the configuration file is not backed up, it may be overwritten during the upgrade.

    2. Stop the server with the appropriate command for your system:
   
        ```shell
        sudo systemctl stop mysql
        ```

    3. Modify the database configuration file, `my.cnf`, as needed (for example, remove deprecated variables, update settings for {{vers}}).

    4. Install Percona Server for MySQL:

        ```shell
        sudo apt update
        sudo apt install curl
        curl -O https://repo.percona.com/apt/percona-release_latest.generic_all.deb 
        sudo apt install gnupg2 lsb-release ./percona-release_latest.generic_all.deb
        sudo apt update
        sudo percona-release setup {{pkg}}
        sudo apt install percona-server-server
        ```

    5. Install the storage engine packages.

        If you used the MyRocks storage engine in Percona Server for MySQL {{vers}}, install the `percona-server-rocksdb` package:

        ```shell
        sudo apt install percona-server-rocksdb
        ```

    6. The mysqld binary automatically runs the upgrade process if needed. To find more information, see [MySQL Upgrade Process :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/upgrading-what-is-upgraded.html).

    7. Restart the service:

        ```shell
        sudo systemctl restart mysql
        ```

    After the service has been successfully restarted, you can use the new Percona Server for MySQL {{vers}}.

=== "RPM-based distributions"

    Run the following commands as root or use the `sudo` command.

    1. Make a full backup (or dump if possible) of your database. Copy the database configuration file, for example, `my.cnf`, to another directory to save it.

    2. Stop the server with the appropriate command for your system:
   
        ```shell
        sudo systemctl stop mysql
        ```

    3. Check your installed packages:

        ```shell
        rpm -qa | grep -i percona-server
        ```

    4. Enable the Percona Server for MySQL {{vers}} repository. The `percona-release setup` command disables the repository of the previous series:

        ```shell
        sudo yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
        sudo percona-release setup {{pkg}}
        ```

    5. Upgrade all installed Percona packages together. Running `yum install percona-server-server` upgrades only the server package and leaves the client, shared libraries, and ICU data files on the old version:

        ```shell
        sudo dnf upgrade 'percona-*'
        ```

    6. Verify that every package listed by the following command shows the {{vers}} version:

        ```shell
        rpm -qa | grep -i percona-server
        ```

    7. Install the storage engine packages.

        If you used the MyRocks storage engine in the previous version, install the `percona-server-rocksdb` package:

        ```shell
        sudo yum install percona-server-rocksdb
        ```

    8. Modify your configuration file, `my.cnf`, as needed (for example, remove deprecated variables, update settings for {{vers}}). If you were using plugins that have been replaced by components in {{vers}}, plan the transition to components. See [Upgrade from plugins to components](./upgrade-components.md) for details.

    9. Validate the configuration with the new `mysqld` binary before you start the server. If the command reports `unknown variable`, remove that option from the configuration file and run the command again:

        ```shell
        sudo mysqld --validate-config --user=mysql
        ```

        The mysqld binary automatically runs the upgrade process if needed. To find more information, see [MySQL Upgrade Process :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/upgrading-what-is-upgraded.html).

    10. Restart the server:

        ```shell
        sudo systemctl restart mysql
        ```

    After the service has been successfully restarted, you can use the Percona Server for MySQL {{vers}}.

## Using standalone packages

Use this method when you cannot use repositories or need to install from manually downloaded packages. This method requires you to manually resolve dependencies.

=== "Debian-derived distributions"

    1. Remove the installed packages with their dependencies:

        ```shell
        sudo apt autoremove percona-server percona-client
        ```

    2. Do the required modifications in the database configuration file `my.cnf`.

    3. Download the following packages for your architecture:

        * `percona-server-server`
        * `percona-server-client`
        * `percona-server-common`
        * `libperconaserverclient24`

        The following example downloads Percona Server for MySQL {{release}} packages for Debian 12:

        ```shell
        wget https://downloads.percona.com/downloads/Percona-Server-{{vers}}/Percona-Server-{{release}}/binary/debian/bookworm/x86_64/Percona-Server-{{release}}-<revision-identifier>-bookworm-x86_64-bundle.tar
        ```

    4. Unpack the bundle to get the packages:

        ```shell
        tar xvf Percona-Server-{{release}}-<revision-identifier>-bookworm-x86_64-bundle.tar
        ```

        After you unpack the bundle, you should see the following packages:

        ```shell
        ls *.deb
        ```

        ??? example "Expected output"

            ```{.text .no-copy}
            libperconaserverclient24_{{release}}-1.bookworm_amd64.deb
            libperconaserverclient24-dev_{{release}}-1.bookworm_amd64.deb
            percona-mysql-router_{{release}}-1.bookworm_amd64.deb
            percona-server-client_{{release}}-1.bookworm_amd64.deb
            percona-server-common_{{release}}-1.bookworm_amd64.deb
            percona-server-dbg_{{release}}-1.bookworm_amd64.deb
            percona-server-js_{{release}}-1.bookworm_amd64.deb
            percona-server-rocksdb_{{release}}-1.bookworm_amd64.deb
            percona-server-server_{{release}}-1.bookworm_amd64.deb
            percona-server-source_{{release}}-1.bookworm_amd64.deb
            percona-server-test_{{release}}-1.bookworm_amd64.deb
            ```

    5. Install Percona Server for MySQL:

        ```shell
        sudo apt install ./*.deb
        ```

        This command installs the packages from the bundle. Another option is to download or specify only the packages you need for running Percona Server for MySQL installation (`libperconaserverclient24_{{release}}-1.bookworm_amd64.deb`, `percona-server-client_{{release}}-1.bookworm_amd64.deb`, `percona-server-common_{{release}}-1.bookworm_amd64.deb`, and `percona-server-server_{{release}}-1.bookworm_amd64.deb`).

        The `percona-server-server` package depends on `percona-telemetry-agent`. The bundle does not include this package. Download it first, as described in [Install Percona Server for MySQL {{vers}} using downloaded DEB packages](apt-download-deb.md).

        Do not use `dpkg -i`. The `dpkg` tool does not resolve dependencies. The `apt` command installs the required packages from the distribution repositories.

    6. The mysqld binary automatically runs the upgrade process if needed. To find more information, see [MySQL Upgrade Process :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/upgrading-what-is-upgraded.html).

    7. Restart the service:

        ```shell
        sudo service mysql restart
        ```

    After the service has been successfully restarted, use the new Percona Server for MySQL {{release}}.

=== "Red Hat-derived distributions"

    1. Check the installed packages:

        ```shell
        rpm -qa | grep percona-server
        ```

        ??? example "Expected output"

            ```{.text .no-copy}
            percona-server-shared-{{release}}.el9.x86_64
            percona-server-shared-compat-{{release}}.el9.x86_64
            percona-server-client-{{release}}.el9.x86_64
            percona-server-server-{{release}}.el9.x86_64
            ```

        You may have the `shared-compat` package, which is required for compatibility.

    2. Remove the packages without dependencies:

        ```shell
        rpm -qa | grep percona-server | xargs rpm -e --nodeps
        ```

        It is important that you remove the packages without dependencies as many packages may depend on these (as they replace `mysql`) and will be removed if omitted.

        To remove the listed packages, run:

        ```shell
        rpm -qa | grep '^mysql-' | xargs rpm -e --nodeps
        ```

    3. Download the packages of the desired series for your architecture from the [download page :octicons-link-external-16:](https://www.percona.com/downloads). The easiest way is to download the bundle which contains all the packages. The following example downloads Percona Server for MySQL {{release}} packages for RHEL 9:

        ```shell
        wget https://downloads.percona.com/downloads/Percona-Server-{{vers}}/Percona-Server-{{release}}/binary/redhat/9/x86_64/Percona-Server-{{release}}-r9927a2fb-el9-x86_64-bundle.tar
        ```

    4. Unpack the bundle to get the packages:

        ```shell
        tar xvf Percona-Server-{{release}}-r9927a2fb-el9-x86_64-bundle.tar
        ```

        After you unpack the bundle, you should see the following packages:

        ```shell
        ls *.rpm
        ```

    5. Install Percona Server for MySQL:

        ```shell
        sudo rpm -ivh percona-server-server-{{release}}.el9.x86_64.rpm \
        percona-server-client-{{release}}.el9.x86_64.rpm \
        percona-server-shared-{{release}}.el9.x86_64.rpm \
        percona-server-shared-compat-{{release}}.el9.x86_64.rpm
        ```

        This command installs only packages required to run the Percona Server for MySQL {{release}}.

        You can install all the packages (for debugging, testing, etc.) with:

        ```shell
        sudo rpm -ivh *.rpm
        ```

        !!! note

            When manually installing packages, you must resolve all the dependencies and install missing ones.

    6. Modify your configuration file, `my.cnf`, as needed (for example, remove deprecated variables, update settings for {{vers}}). If you were using plugins that have been replaced by components in {{vers}}, plan the transition to components. See [Upgrade from plugins to components](./upgrade-components.md) for details.

        RHEL or derivatives automatically backs up the previous configuration file to `/etc/my.cnf.rpmsave` and installs the default `my.cnf`. After the upgrade/install process completes, you can restore your configuration from the backup (after removing all unsupported system variables).

    7. The mysqld binary automatically runs the upgrade process if needed. To find more information, see [MySQL Upgrade Process :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/upgrading-what-is-upgraded.html).

    8. Restart the server:

        ```shell
        sudo service mysql restart
        ```

    After the service has been successfully restarted, you can use the new Percona Server for MySQL {{release}}.

## Post-upgrade validation

After completing the upgrade, follow the post-upgrade validation steps in the [upgrade checklist](./upgrade-checklist-8.4.md#post-upgrade-validation).

## Further reading

* [Upgrade overview](./upgrade.md)
* [Upgrade checklist for {{vers}}](./upgrade-checklist-8.4.md)
* [Upgrade strategies](./upgrade-strategies.md)
* [MySQL upgrade paths and supported methods](./mysql-upgrade-paths.md)
* [Upgrade from plugins to components](./upgrade-components.md)
* [Downgrade options](./downgrade.md)
* [Breaking and incompatible changes in {{vers}}](./8.4-breaking-changes.md)
* [Compatibility and removed items in {{vers}}](./8.4-compatibility-and-removed-items.md)
* [Defaults and tuning guidance for {{vers}}](./8.4-defaults-and-tuning.md)
* [Percona Toolkit updates for {{vers}}](./percona-toolkit-8.4-updates.md)

