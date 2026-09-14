### Maven configuration info
```
mvn -v
```

### Run a test phase (it will run all the preceding phases, such as validate & compile, after clean 
```
mvn clean test
mvn -s path/to/specific/settings-file -f path/to/specific/pom-file clean test
```

### Package (skip tests) is the phase after test
```
mvn [clean] package [-DskipTests]
```

### Verify is the phase between package and install for pre-release to ensure testing and format with the profile api-doc
```
mvn [clean] verify -P api-doc
```

### Install into the repository [after clean] [force to update snapshots on remote repositories] or use one particular profile with debug info
```
mvn [-U] [clean] install
mvn clean install -P profileID -e -X
```

### List all the active profiles and where they are defined (pom.xml, profiles.xml, or ~/.m2/settings.xml, etc)
```
mvn help:active-profiles
```

### Show the effective global and user setting
```
mvn help:effective-settings
```

### Run a specific goal in the plugin via "mvn <plugin_name>:<goal_name>", such as
```
mvn jacoco:report
mvn spring-boot:help
```

### Run the SpringBoot application
```
mvn spring-boot:run
```

### Run the Java application
```
mvn exec:java
```

### Fetch the dependent artifact and store it into the default maven repository [with package type]
```
mvn dependency:get -DgroupId=the.pkg.group.id -DartifactId=the.pkg.artifactId. -Dversion=the.pkg.version [-Dpackaging=jar]
```

### Create and show the dependency tree [with debug info and verbose info on version merge or omission][on specific artifact]
```
mvn dependency:tree [-X -Dverbose] [-f path/to/artifact/the-artifact.pom] [-Dincludes=org.apache.commons:commons-lang3]
```

### Analyze and Resolve the dependencies [update snapshots with debug info]
```
mvn dependency:analyze
mvn dependency:resolve [-U -X]
```

### Purge local repository [ with verbose output and other options]
```
mvn dependency:purge-local-repository [-Dverbose -Dinclude:myorg.group.id -DresolutionFuzziness=groupId -Dexclude=myorg.myproject.myartifact]
```

### Reference

* https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html
* [maven automation](https://github.com/yibinericxia/documents/wiki/automation)