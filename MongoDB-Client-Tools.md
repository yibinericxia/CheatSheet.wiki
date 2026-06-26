### MongoDB Compass
Install
```
brew install --cast mongodb-compass
```

### MongoDB Shell
Install
```
brew install mongosh
```
Run
```
mongosh
```
after connection, you can run mongo commands
```
db.version()
```
or
```
mongosh mongodb --eval "show dbs"
mongosh mongodb --eval "db.version()"
```