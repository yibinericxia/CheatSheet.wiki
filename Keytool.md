### Overview

It is a utility tool which manages a keystore (database) of cryptographic keys, X.509 certificate chains, and trusted certificates.

### View

* View certificate
```
keytool -printcert -file path/to/filename.cer
```

* View keystore
```
keytool -list -keystore 'path/to/cacerts' [-alias aliasName] [-storepass password]
```

### Store certificate into keystore, use nexus certificate as an example
keytool -import -alias nexusproca -file 'path/to/nexuspro.cer' -keystore 'path/to/JAVA_HOME/lib/security/cacerts'


