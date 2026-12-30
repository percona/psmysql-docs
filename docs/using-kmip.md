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

## TLS verification

The configuration file for the KMIP keyring accepts the following Transport Layer Security (TLS) options:

| Option | Type | Required | Default | Description |
|---|---|---|---|---|
| `tls_peer_verification` | boolean | No | `true` | When `true`, verifies the TLS certificate of the KMIP server against `server_ca`. The default was `false` before Percona Server for MySQL 9.7.4-5 |
| `tls_hostname_verification` | boolean | No | `false` | When `true`, verifies `server_addr` against the Subject Alternative Name (SAN) or Common Name (CN) of the KMIP server certificate. Requires `tls_peer_verification` to be `true` |

Starting with Percona Server for MySQL 9.7.4-5, `tls_peer_verification` defaults to `true`. The KMIP keyring component rejects connections to KMIP servers that present a certificate that `server_ca` does not validate. In earlier versions, the default is `false`.

Existing server certificates may not name `server_addr`. For this reason, `tls_hostname_verification` defaults to `false`. Enable both options in production deployments. Starting with Percona Server for MySQL 9.7.4-5, the component writes an error log warning while either option is `false`.

For peer verification, set `server_ca` to the certificate of the certificate authority that signed the KMIP server certificate. Do not use the server certificate itself. To enable hostname verification, set `server_addr` to match the SAN or CN of the KMIP server certificate.

!!! important

    Check `server_ca` before you upgrade to 9.7.4-5 or a higher version. If `server_ca` does not validate the KMIP server certificate, the component cannot connect to the KMIP server. The keyring then does not load. The error log then contains `certificate verify failed`. To keep the earlier behavior, set `tls_peer_verification` to `false` in the configuration file. The component then does not verify the KMIP server certificate.

## Key owners

Starting with Percona Server for MySQL 9.7.4-5, the KMIP keyring component stores the owner of each key. Keys keep their owner after a restart. Keys stored by earlier versions load with no owner.
