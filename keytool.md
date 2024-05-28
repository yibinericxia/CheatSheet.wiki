### Overview

It is a utility tool which manages a keystore (database) of cryptographic keys, X.509 certificate chains, and trusted certificates.

### View

* View certificate (in verbose)
```
keytool -printcert -file path/to/filename.cer [-v]
```

* View keystore
```
keytool -list -keystore 'path/to/cacerts' [-alias aliasName] [-storepass password]
```

### Import certificate into keystore, use nexus certificate as an example
```
keytool -import -alias nexusproca -file 'path/to/nexuspro.cer' -keystore 'path/to/JAVA_HOME/lib/security/cacerts'
```

### Generate key pair
```
keytool -genkeypair -alias myServer -keysize 1024 -keypass changeit -storepass changeit -keystore path/to/file.jks (or path/to/cacerts)
```
