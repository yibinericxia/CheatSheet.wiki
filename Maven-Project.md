### Create a new project
> mvn archetype:generate -DgroupId=com.company-name.project-name -DartifactId=app-name -DarchetypeArtifactId=archetype-name -DinteractiveMode=false

### Make project to support eclipse
> mvn eclipse:eclipse

### Run SpringBoot Maven project
> mvn spring-boot:run -dspring-boot.run.jvmArguments="-Dserver.port=8080 ..."