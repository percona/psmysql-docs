# Use the Key Management Interoperability Protocol (KMIP)

Percona Server for MySQL supports the [OASIS Key Management Interoperability Protocol (KMIP) :octicons-link-external-16:](https://docs.oasis-open.org/kmip/kmip-spec/v2.0/os/kmip-spec-v2.0-os.html). This implementation was tested with:
- [PyKMIP server :octicons-link-external-16:](https://pykmip.readthedocs.io/en/latest/server.html)
- [HashiCorp Vault Enterprise KMIP Secrets Engine :octicons-link-external-16:](https://developer.hashicorp.com/vault/docs/secrets/kmip)
- [Thales CipherTrust Manager :octicons-link-external-16:](https://cpl.thalesgroup.com/encryption/ciphertrust-manager)
- [Fortanix Data Security Manager :octicons-link-external-16:](https://www.fortanix.com/products/data-security-manager)

KMIP enables communication between key management systems and the database server. The protocol can do the following:

* Streamline encryption key management

* Eliminate redundant key management processes

## Component installation

--8<--- "keyring-components-installation.md"

For more information, see [Installing and Uninstalling Components :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/component-loading.html).

The following is an example of a global manifest file that does not use local manifests:

```json
{
 "read_local_manifest": false,
 "components": "file://component_keyring_kmip"
}
```

The following is an example of a global manifest file that points to a local manifest file:

```json
{
 "read_local_manifest": true
}
```

The following is an example of a local manifest file:

```json
{
 "components": "file://component_keyring_kmip"
}
```

The configuration settings are either in a global configuration file or a local configuration file. The settings are the same. 

??? example "Example of a configuration file in JSON format"

     ```json
     {
      "server_addr": "127.0.0.1",
      "server_port": "5696",
      "client_ca": "client_certificate.pem",
      "client_key": "client_key.pem",
      "server_ca": "root_certificate.pem"
     }
     ```

For more information, see [Keyring Component installation :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/keyring-component-installation.html).

## Key owners

A key owner is the user account that a key belongs to. For example, the `keyring_udf` functions store each key under the `user@host` account that creates the key.

Versions of `component_keyring_kmip` earlier than Percona Server for MySQL 9.7.4-5 lose the key owner after a server restart or a keyring reload.

Starting with Percona Server for MySQL 9.7.4-5, `component_keyring_kmip` has the following behavior:

* The component stores the key owner with the KMIP object

* Keys keep their owner after a restart

* Keys from earlier versions load without an owner
