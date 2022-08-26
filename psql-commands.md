### Connect (in case another host with SSL mode)

```
psql -d dbname -u myusername [-h hostname] ["sslmode=required"]
```

### Change your password

```
postgresdb=# \password myusername
Enter new password for user "myusername": mypassword
Enter it again: mypassword
postgresdb=# \q
```

### show help
```
postgresdb=# \?
postgresdb=# \h select
```

### show the version
```
postgresdb=# select version();
```

### show the command history
```
postgresdb=# \s
```

### list users
```
postgresdb=# \du
```

### list schema
```
postgresdb=# \dn
```

### list and describe table
```
postgresdb=# \dt
postgresdb=# \t tablename
```

### list functions
```
postgresdb=# \df
```

### list views
```
postgresdb=# \dv
```

### turn on/off query execution time
```
postgresdb=# \timing
```

### quit psql
```
postgresdb=# \q
```
