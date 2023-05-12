### Gradle Info
```
gradle -v
```

### Use the build-in task init to create a Gradle project or convert a Maven project
```
gradle init
```

### Use init to create a Gradle project with a specific type
```
gradle init --type java-application
```

### Gradle Wrapper

The Gradle Wrapper is preferred as it does not require Gradle to be installed, so ./gradlew can be invoked for build, run, etc.
```
gradle wrapper --gradle-version x.x.x
```
