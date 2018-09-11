In this article, we will discuss important annotation of Spring Boot that is @EnableAutoConfiguration Annotation with an example.

## @EnableAutoConfiguration Annotation Overview
@EnableAutoConfiguration annotation tells Spring Boot to “guess” how you want to configure Spring, based on the jar dependencies that you have added. Since spring-boot-starter-web added Tomcat and Spring MVC, the auto-configuration assumes that you are developing a web application and sets up Spring accordingly.

When we add the below spring-boot-starter-web dependency to maven pom.xml then @EnableAutoConfiguration annotation tells Spring Boot to “guess” and auto-configure of Spring application.
```XML
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
When using @SpringBootApplication annotation, the auto-configuration of the context is automatically enabled and adding this annotation has therefore no additional effect.
## @EnableAutoConfiguration Annotation Example
Let's add @EnableAutoConfiguration annotation to Application class or Main class to enable auto-configuration feature.
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;

@EnableAutoConfiguration
public class Application {

	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
}
```
## @EnableAutoConfiguration Annotation Optional Elements
* Class<?>[]	exclude - Exclude specific auto-configuration classes such that they will never be applied.
* String[]	excludeName - Exclude specific auto-configuration class names such that they will never be applied.

Example: In this example, we are excluding ThymeleafAutoConfiguration.
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.boot.autoconfigure.thymeleaf.ThymeleafAutoConfiguration;

@EnableAutoConfiguration(exclude = ThymeleafAutoConfiguration.class)
public class Application {

	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
}
```
We can also exclude multiple specific auto-configuration class names using String[] excludeName attribute, for example:
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;

@EnableAutoConfiguration(excludeName = {"ThymeleafAutoConfiguration","MongoHealthIndicatorAutoConfiguration"})
public class Application {

	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
}
```
