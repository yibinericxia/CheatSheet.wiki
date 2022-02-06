### nc (netcat): network connection via TCP/UDP

Port scan
```
nc -z sentiworks.com 20-80
```

Get server info with timeout
```
nc -w 10 sentiworks.com 20-80
```