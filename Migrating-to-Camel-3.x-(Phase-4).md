# Major Highlights for Camel Migration (Phase 4)
In this next phase we replace the way the `CamelContext` is auto-configured. 
This phase adds Spring Boot and removes the need for the Spring XML file and Camel `Main`. 

The Camel/Spring Boot component provides an "opinionated auto-configuration" of Camel context and routes.  
- [Camel Spring Boot Starters](https://camel.apache.org/camel-spring-boot/3.18.x/index.html)

This phase will:
- Migrate the application to use Spring Boot
   - removes Camel Main in favor of Spring Boot

## Access to this version of the migration
The branch `camel3xPhase4SpringBoot` will contain the Camel 3.x version of the application after phase 4 is completed
To access that version of the code locally

    git checkout tags/camel3xPhase4SpringBoot -b camel3xPhase4Branch

### Building the application
From a terminal the application can be built:

    mvn clean install

### Running the application
From a terminal the application can be run:

    mvn spring-boot:run

# Overview of the changes

## Replacing Camel Main and Spring XML with Spring Boot
The following changes will need to be done to the pom.xml file:
- add a dependency management section 
  - add spring-boot-dependencies
  - add camel-spring-boot-bom
- remove the following dependencies
  - spring-core
  - spring-context
  - camel-spring-main
  - camel-spring-xml
- add the following dependencies
  - camel-spring-boot-starter
- update the plugins
  - remove camel-maven-plugin
  - add spring-boot-maven-plugin

Replace the custom class `CamelSpringMain` we were using with the custom class `CamelSpringBootMain`. 
This new class will be annotated with `@SpringBootApplication` that essentially replaces the setting of the `ApplicationContext` we were doing before. 

We will also delete the `beans.xml` file and add an `application.yml` file.
The `@ComponentScan` in our `CamelSpringBootMain` replaces this comparable line in the beans.xml 

    // beans.xml
    <context:component-scan base-package="codesmell.config"/>

    // annotation 
    @ComponentScan(basePackages = "codesmell.config")

We are now able to run the application using the following on the CLI

    mvn spring-boot:run

## Updating the unit tests
The unit tests all work as currently written. 
However, like the application prior to converting it to Spring Boot, it relies on an XML file to manage the Spring dependencies. 

    @CamelSpringTest
    @ContextConfiguration(
    locations = {"classpath:MultiRouteTest-context.xml"},
    classes = {BeanConfig.class, CamelRoutesConfig.class})
    @DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)
    public class MultiRouteTest {

We can revamp this test to use Spring Boot as well. 
We will need to:
- add `spring-boot-starter-test` dependency to the pom
- remove `spring-test` dependency from the pom
- remove the `src/test/resources/MultiRouteTest-context.xml` file
- update the test classes

The test annotations will now look like this:

    @CamelSpringBootTest
    @SpringBootTest
    public class MultiRouteTest {

