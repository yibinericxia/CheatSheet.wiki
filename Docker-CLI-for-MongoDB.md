### Pull its latest image or its the community version
```
docker pull mongo:latest
docker pull mongodb/mongodb-community-server:latest
```

### Run
```
docker run -d --name mongodb \
  -v /path/to/local/volume:/data/db \
  -p 27017:27017 \
  mongodb/mongodb-community-server:latest
```


