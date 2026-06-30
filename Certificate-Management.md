# Certificate Management

TLS-encrypted connections to external servers (e.g. MQTT over TLS) require certificates.

All certificate and key files must be in PEM format, located in the root `/` directory, and follow this naming convention (case-sensitive):

- **`ca.crt`** — Certificate Authority for the TLS connection
- **`client.crt`** — Client certificate for client certificate authentication
- **`client.key`** — Client private key for client certificate authentication

Certificate files can be uploaded via the Web UI's file upload function, or transferred from an SD card using the AUX Button method (see [[Network Configuration|Network-Configuration]]).
