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

### netstat : network status

Display all network configuration and status
```
netstat -ano
```
