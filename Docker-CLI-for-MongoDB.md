### Pull its latest image or its community version
```
docker pull mongo:latest
docker pull mongodb/mongodb-community-server:latest
```

### Run with optional username/password & volume
```
docker run -d --name mongodb \
  [-e MONGO_INITDB_ROOT_USERNAME=myusername \]
  [-e MONGO_INITDB_ROOT_PASSWORD=mypassword \]
  [-v /path/to/local/volume:/data/db \]
  -p 27017:27017 \
  mongodb/mongodb-community-server:latest
```


