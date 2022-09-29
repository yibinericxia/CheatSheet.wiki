### pg_dump

Dump the database of mydb into a dump file "mydb.dump"
```
pg_dump -Fc mydb > mydb.dump
```

### pg_restore

Restore the database from the dump file with the same database name (after "dropdb mydb")
```
pg_restore -C -d postgres mydb.dump
```
Restore the database from the dump file using the new database name (after "createdb -T template0 newdb")
```
pg_restore -d newdb mydb.dump
```