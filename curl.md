### Security

Do NOT put your password in curl command as it will be saved in Shell history. Just use 
'''
curl -u username ...
'''
and enter your password after prompt

### SOAP
Use request XML file as the data, such as
'''
curl -v --data @request.xml ...
'''

### Retrieve all information 
Include redirects
'''
curl -v -L ...
'''