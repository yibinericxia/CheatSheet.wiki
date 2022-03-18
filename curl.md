### Security

Do NOT put your password in curl command as it will be saved in Shell history. Just use 
```
curl --user/-u username ...
```
and enter your password after prompt. If Auth2 is used, we can apply the access token in the header:
```
curl -H "Authorization: Bearer the-access-token-string" endpont
```

### SOAP
Use request XML file as the data, such as
```
curl -v --data/-d @request.xml ...
```

### REST API
Post with data
```
curl --data/-d "key1=value1&key2=value2" endpoint
curl --data/-d '{"key1":"value1","key2":"value2"}' -H "Content-Type: application/json" endpoint
curl --data/-d @request.json -H "Content-Type: application/json" -H "Accept: application/json" endpoint
```
Put with data
```
curl --data/-d "key1=value1&key2=value2" -X PUT endpoint
```
Delete
```
curl -X Delete endpoint
```

### Retrieve all information 
Include redirects
```
curl -v -L ...
```