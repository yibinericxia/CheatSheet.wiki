### Connect (in case another host)

```
psql -d dbname -U myusername [-h hostname]
```

### Connect and run a command with the results saved in a file

```
psql -d dbname -U myusername [-h hostname] -c "select * from mytable" >> myfilename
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

### show the command history [and save it to a file]
```
postgresdb=# \s [filename]
```

### list and switch database
```
postgresdb=# \l
postgresdb=# \c dbName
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

### open editor (if alternative editor has been specified)
```
postgresdb=# \e
```

### save the query results in csv file (with header)
```
postgresdb=# \copy (select * from mytable) to path/to/filename.csv csv [header];
```

### run commands from a file
```
postgresdb=# \i path/to/filename
```

### stop[or specify] a file for output instead of the terminal
```
postgresdb=# \o [filename]
```

### run a shell command
```
postgresdb=# \! shell-command
```

### quit psql
```
postgresdb=# \q
```
