### Gradle Info 

```
# show gradle daemons status or (all) tasks
./gradlew --status
./gradlew tasks [--all]
```

### Gradle Build with options like parallel, refresh dependencies, debug, (full) stack trace, info, exclude the test task, etc.
```
./gradlew clean build [--parallel] [--refresh-dependencies]
./gradlew build [-d/--debug] [-s/--stacktrace] [-S/--full-stacktrace] [--info] [-x/--exclude-task test]
```

### Generate dependency tree (with particular configuration) or Show insight on particular dependency
```
./gradlew -q dependencies [--configuration compileClasspath/runtimeClasspath]
./gradlew -q dependencyInsight --dependency azure-core --configuration compileClasspath
```

### Test
```
./gradlew test --debug-jvm
```