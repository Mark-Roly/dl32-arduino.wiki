# FTP Access

The unit runs an onboard FTP server (enabled via the configuration file). When connected to a Wi-Fi network, it can be accessed at:

```
ftp://[Device_ip_address]/
```

> **IMPORTANT:** Some clients, like FileZilla, can connect and list contents but do not support transferring files to or from the FFAT filesystem. If a GUI-based FTP client is required, use **WinSCP**, which has been validated to work correctly.
