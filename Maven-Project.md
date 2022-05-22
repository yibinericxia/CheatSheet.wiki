### Create a new project
> mvn archetype:generate -DgroupId=com.company-name.project-name -DartifactId=app-name -DarchetypeArtifactId=archetype-name -DinteractiveMode=false

### Make project to support eclipse
> mvn eclipse:eclipse

### Run Spring Boot application or repackage
> mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Dserver.port=8080 ..."

> mvn spring-boot:repackage

We can use the environment variable $MAVEN_OPTS
> export MAVEN_OPTS=-Xmx1024m -XX:MaxMetaspaceSize=256m

We can check the content of the .jar file
> jar tf path/to/xx.jar

> unzip -l path/to/xx.jar