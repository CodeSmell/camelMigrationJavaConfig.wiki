# Major Highlights for Camel Migration (Phase 2)

This phase will:
- Migrate the application from 3.14.0 to Camel 3.18.0
   - At the time this sample was written 3.18 was the most current LTS
   - move from JDK 8 to JDK 17
   - evaluate options with Java-Config removal

Making the jump from 3.14.x to 3.18 is aided by checking out the changes in the non-LTS versions
- [Upgrading from 3.14 to 3.15](https://camel.apache.org/manual/camel-3x-upgrade-guide-3_15.html)
- [What's new in 3.15](https://camel.apache.org/blog/2022/02/camel315-whatsnew/)
- [What's new in 3.16](https://camel.apache.org/blog/2022/03/camel316-whatsnew/)
- [What's new in 3.17](https://camel.apache.org/blog/2022/05/camel317-whatsnew/)
- [What's new in 3.18](https://camel.apache.org/blog/2022/07/RELEASE-3.18.0/)

## Access to this version of the migration
The branch `camel3xPhase2Xml` will contain the Camel 3.x version of the application after phase 2 is completed
To access that version of the code locally

    git checkout tags/camel3xPhase2Xml -b camel3xPhase2Branch

### Building the application
From a terminal the application can be built:

	mvn clean install

### Running the application
From a terminal the application can be run:

    mvn camel:run

# Change the JDK
## Install JDK 17
- [Installing Azul Zulu JDK 17](https://docs.azul.com/core/zulu-openjdk/install/macos)

  This will be installed here by default

     /Library/Java/JavaVirtualMachines

## Change the JDK in the Terminal
A nice tool to manage multiple JDKs on the Mac [is jEnv](https://www.jenv.be/)

After installing Zulu 17 we need to add it to jEnv

    $> jenv add /Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home

Check all the JDKs managed by jEnv

    $> jenv versions
       * oracle64-1.8.0.211
       zulu64-1.8.0.212
       zulu64-11.0.13
       zulu64-17.0.3

Set the JDK to 17

    $> jenv global zulu64-17.0.3

### Change the JDK to 17 in the pom

    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>

## Change the JDK to 17 in your IDE

![Issues](https://github.com/CodeSmell/camelMigrationJavaConfig/blob/main/ChangeTheJDK.png)

# Outline of changes in this phase
## Change the Camel version in the pom
Change the Camel version from

    <camel.version>3.14.3</camel.version>

To

    <camel.version>3.18.0</camel.version>

Doing a build will result in the following error:

    Unresolved dependency: 'org.apache.camel:camel-spring-javaconfig:jar:3.18.0'

So we will also have to remove that dependency from the pom file.

If we had not changed the JDK to 11 or higher there would also have been this error:

    class file has wrong version 55.0, should be 52.0

## Replace Spring Java-Config
With the [Spring Java-Config module](https://camel.apache.org/components/3.14.x/others/spring-javaconfig.html), an application could use helper classes to [configure the `CamelContext` in Spring](https://camel.apache.org/manual/camelcontext.html).
This was used in the Camel 2.x and initial migration to Camel 3.x.

    @Configuration
    public class CamelContextConfig extends CamelConfiguration {

This module was removed in Camel 3.15.

- delete `CamelContextConfig` class which relied on `CamelConfiguration`
- change `CamelSpringMain` which uses `org.apache.camel.spring.javaconfig.Main` 

### Main without Spring
The `...spring.javaconfig.Main` could be swapped out to use `org.apache.camel.main.Main`. 
However, that would seem to be a bigger change as our application relies on Spring to manage dependencies. 
For anyone interested in this approach [checkout the example in Camel repo](https://github.com/apache/camel-examples/tree/main/examples/main).

### Main with Spring
We will swap out the  `...spring.javaconfig.Main` with `org.apache.camel.spring.Main`. 

We will replace the following:

    org.apache.camel.spring.javaconfig.Main camelSpringMain = new Main();
    camelSpringMain.setBasedPackages("codesmell.config");

with the following:

    ApplicationContext ctx = new ClassPathXmlApplicationContext("META-INF/spring/beans.xml");
    org.apache.camel.spring.Main camelSpringMain = new Main();
    camelSpringMain.setApplicationContext((AbstractApplicationContext) ctx);

This approach relies on a Spring XML file to kick things off. However, we can still use Java DSL to define our Camel routes. 
We just are using the XML to let Camel configure our `CamelContext`. We will reply on component scanning to manage the rest. 

    <!-- 
        this is similar to doing this 
        camelSpringMain.setBasedPackages("codesmell.config");
    -->
    <context:component-scan base-package="codesmell.config"/>
    
    <camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
        <contextScan/>
    </camelContext>

To get all of this working we need to add the following dependencies to the pom file
  
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-spring-main</artifactId>
        <version>${camel.version}</version>
    </dependency>  
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-spring-xml</artifactId>
        <version>${camel.version}</version>
    </dependency>

