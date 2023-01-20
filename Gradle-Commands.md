### Gradle Info
```
gradle -v
```

### Gradle Build with options like debug, (full) stack trace, info, skip test, etc.
```
gradle clean build --parallel
gradle build [-d/--debug] [-s/--stacktrace] [-S/--full-stacktrace] [--info] [-x test]
```

### Test, Refresh dependencies
```
gradle test --debug-jvm
gradle clean build --refresh-dependencies
```