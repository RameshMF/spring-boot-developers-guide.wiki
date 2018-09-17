In this article, we will discuss how Spring Boot Starter Parent helps with managing dependency versions, the Java version used by the project and the default configuration for plug-ins.

In this article, we will discuss spring-boot-starter-parent dependency with respect to maven.

## What is the Spring Boot Starter Parent and How to use it?
All Spring Boot projects typically use spring-boot-starter-parent as the parent in pom.xml.
```xml
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.4.0.RELEASE</version>
    </parent>
```
Parent Poms allow you to manage the following things for multiple child projects and modules:

* Configuration - Java Version and Other Properties
* Dependency Management - Version of dependencies
* Default Plugin Configuration


Maven users can inherit from the spring-boot-starter-parent project to obtain sensible defaults. The parent project provides the following features:

* Java 1.8 as the default compiler level.
* UTF-8 source encoding.
* A Dependency Management section, inherited from the spring-boot-dependencies pom, that manages the versions of common dependencies. This dependency management lets you omit <version> tags for those dependencies when used in your own pom.
* An execution of the repackage goal with a repackage execution id.
* Sensible resource filtering.
* Sensible plugin configuration (exec plugin, Git commit ID, and shade).
* Sensible resource filtering for application.properties and application.yml including profile-specific files (for example, application-dev.properties and application-dev.yml)
Note that, since the application.properties and application.yml files accept Spring style placeholders (${…}), the Maven filtering is changed to use @..@ placeholders. (You can override that by setting a Maven property called resource.delimiter.)
