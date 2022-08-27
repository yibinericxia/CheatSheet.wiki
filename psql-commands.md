### Connect (in case another host)

```
psql -d dbname -U myusername [-h hostname]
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
postgresdb=# \dt schemaname.*
postgresdb=# \d schemaname.tablename
```

### list indexes
```
postgresdb=# \di schemaname.*
```

### list functions
```
postgresdb=# \df schemaname.*
```

### list views
```
postgresdb=# \dv schemaname.*
```

### turn on/off query execution time
```
postgresdb=# \timing
```

### quit psql
```
postgresdb=# \q
```
