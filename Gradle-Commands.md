### Gradle Info
```
gradle -v
```

### Gradle Build with options like debug, (full) stack trace, info, exclude the test task, etc.
```
gradle clean build --parallel
gradle build [-d/--debug] [-s/--stacktrace] [-S/--full-stacktrace] [--info] [-x/--exclude-task test]
```

### Generate, test, refresh dependencies
```
gradle -q dependencies
gradle test --debug-jvm
gradle clean build --refresh-dependencies
```