### Gradle Info 
In Windows, you may use gradlew
```
# show gradle daemons status or (all) tasks
gradle --status
./gradlew tasks [--all]
```

### Gradle Build with options like parallel, refresh dependencies, debug, (full) stack trace, info, exclude the test task, etc.
```
gradle clean build [--parallel] [--refresh-dependencies]
gradle build [-d/--debug] [-s/--stacktrace] [-S/--full-stacktrace] [--info] [-x/--exclude-task test]
```

### Generate dependency tree (with particular configuration) or Show insight on particular dependency
```
gradle -q dependencies [--configuration compileClasspath/runtimeClasspath]
gradle -q dependencyInsight --dependency azure-core --configuration compileClasspath
```

### Test
```
gradle test --debug-jvm
```