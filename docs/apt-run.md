# Run Percona Server for MySQL {{vers}} after APT repository installation

Percona Server for MySQL stores the data files in `/var/lib/mysql/` by
default. You can find the configuration file that is used to manage Percona Server for MySQL in `/etc/mysql/my.cnf`.

!!! note

    Debian and Ubuntu installation doesn’t automatically create a special `debian-sys-maint` user which can be used by the control scripts to control the Percona Server for MySQL `mysqld` and `mysqld_safe` services which was the case with previous Percona Server for MySQL versions. If you still require this user you’ll need to create it manually.

Run the following commands as root or by using the sudo command
{.power-number}

1. Starting the service

	Percona Server for MySQL is started automatically after it gets installed unless it
	encounters errors during the installation process. You can also manually
	start it by running: `service mysql start`


2. Confirming that service is running. You can check the service status by
	running: `service mysql status`


3. Stopping the service

	You can stop the service by running: `service mysql stop`


4. Restarting the service. `service mysql restart`

!!! note

    Supported Debian and Ubuntu releases use [systemd :octicons-link-external-16:](https://systemd.io/) as the default system and service manager. Use `systemctl` instead of `service` for all of these commands. For example, run `systemctl status mysql`.

## Working with AppArmor

For information on AppArmor, see [Working with AppArmor](apparmor.md).

