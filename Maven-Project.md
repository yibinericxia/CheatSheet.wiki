### Create a new project
> mvn archetype:generate -DgroupId=com.company-name.project-name -DartifactId=app-name -DarchetypeArtifactId=archetype-name -DinteractiveMode=false

### Make project to support eclipse
> mvn eclipse:eclipse

### Run Spring Boot application 
> mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Dserver.port=8080 ..."

We can use the environment variable $MAVEN_OPTS
> export MAVEN_OPTS=-Xmx1024m -XX:MaxMetaspaceSize=256m