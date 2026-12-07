> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-server/9.7/llms.txt).

# Keyring components overview

Percona Server supports a keyring that enables internal server components to store sensitive information securely for later retrieval.

Warning

Enable only one keyring component at a time for each server instance. Enabling multiple keyring components is not supported and may result in data loss.

Percona Server supports the following keyring components:

[Get Started with component keyring](https://docs.percona.com/percona-server/9.7/quickstart-component-keyring.md)

[Use the keyring file component](https://docs.percona.com/percona-server/9.7/use-keyring-file.md)

[Use the Percona encrypted keyring file component](https://docs.percona.com/percona-server/9.7/use-percona-keyring-encrypted-file.md)

[Use the keyring vault component](https://docs.percona.com/percona-server/9.7/use-keyring-vault-component.md)

[Use the Key Management Interoperability Protocol (KMIP)](https://docs.percona.com/percona-server/9.7/using-amz-kms.md)

[Use the Amazon Key Management Service (AWS KMS)](https://docs.percona.com/percona-server/9.7/using-kmip.md)
