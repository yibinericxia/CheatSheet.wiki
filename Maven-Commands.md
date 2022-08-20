### Maven configuration info
> mvn -v

### Install into the repository [after clean] [force to update snapshots on remote repositories]
> mvn [-U] [clean] install

### Run the tests
> mvn [clean] test

### Run a specific goal in the phase via "mvn <plugin_name>:<goal_name>", such as
> mvn jacoco:report

### Run the Java application
> mvn exec:java

### Run the SpringBoot application
> mvn spring-boot:run

### Create and show the dependency tree [with debug info]
> mvn dependency:tree [-X]

### Resolve the dependencies [update snapshots with debug info]
> mvn dependency:resolve [-U -X]

### Purge local repository [ with verbose output and other options]
> mvn dependency:purge-local-repository [-Dverbose -Dinclude:myorg.group.id -DresolutionFuzziness=groupId -Dexclude=myorg.myproject.myartifact]

### Package (skip tests)
> mvn [clean] package [-DskipTests]

### Reference
https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html