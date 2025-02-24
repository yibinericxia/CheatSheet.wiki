### nc (netcat): network connection via TCP/UDP

Check server
```
nc yahoo.com 80
GET / HTTP/1.1
(carriage return)
(carriage return)
```
Port scan
```
nc -z sentiworks.com 20-80
```

Get server info with timeout
```
nc -w 10 sentiworks.com 20-80
```

Send email using the specific email host and port number (with debugging), just like telnet
```
nc [-zv] $email-host $port
```

### netstat : network status

Display all network configuration and status
```
netstat -ano
```

### dig

Dig DNS (ip address only)
```
dig google.com [+short]
```

### whois

Get domain related info, such as subnet info for IP verification
```
whois google.com
```

### telnet

Check connection with url port
```
telnet gateway.company.com 443
```

Send email (with ehlo, mail from:, rcpt to:, data, subject, quit, etc)
```
telnet mailserver.host.address 25
```

### openssl

Extract certificates from keystore
```
openssl pkcs12 -nokeys -in 'path/to/cacerts' -out certificates.pem
```

### traceroute

Trace each device
```
traceroute -I google.com
```
