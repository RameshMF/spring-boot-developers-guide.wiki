In this article, we will discuss how to deploy a Spring Boot web application WAR file to the external Tomcat servlet container.

For Spring Boot WAR deployment, we need to do three steps:
1. Change the packaging type.
If you are using Maven, then in pom.xml, change the packaging type to war.
```xml
<packaging>war</packaging>
```
2.  Add spring-boot-starter-tomcat as the provided scope
```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-tomcat</artifactId>
			<scope>provided</scope>
		</dependency>
```
3. Spring Boot Application or Main class extends SpringBootServletInitializer
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;

@SpringBootApplication
public class Springboot2WebappJspApplication extends SpringBootServletInitializer{

	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
		return application.sources(Springboot2WebappJspApplication.class);
	}
	
	public static void main(String[] args) {
		SpringApplication.run(Springboot2WebappJspApplication.class, args);
	}
}
```
