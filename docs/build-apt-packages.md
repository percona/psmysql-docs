# Build APT packages

To build your own Debian or Ubuntu (dpkg) packages of Percona Server for MySQL, start with the source tarball. Download the tarball as described in [Install Percona Server for MySQL from a source tarball](source-tarball.md).

Extract the source tarball:

```shell
tar xfz percona-server-{{release}}.tar.gz
cd percona-server-{{release}}
```

Copy the Debian packaging in the directory that Debian expects it to be in:

```shell
cp -ap build-ps/debian debian
```

Update the changelog for your distribution. This example uses the unstable distribution, `sid`. Set the version number to the release version. The trailing `1` is the revision of the Debian packaging.

```shell
dch -D unstable --force-distribution -v "{{release}}-1" "Update to {{release}}"
```

Build the Debian source package:

```shell
dpkg-buildpackage -S
```

Use sbuild to build the binary package in a chroot:

```shell
sbuild -d sid percona-server_{{release}}-1.dsc
```

Use different distribution options for `dch` and `sbuild` to build binary packages for other Debian and Ubuntu releases.

!!! note

    The Debian packaging in `build-ps/debian/rules` builds the [PAM Authentication Plugin](pam-plugin.md). The packaging sets `-DWITH_PAM=ON`, so no extra option is required.
