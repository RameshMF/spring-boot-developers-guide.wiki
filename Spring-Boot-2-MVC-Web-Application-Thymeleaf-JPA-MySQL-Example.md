In this article, we will learn how to develop a Spring MVC web application using Spring boot 2, Thymeleaf, Hibernate 5, JPA, Maven, and MySQL database.

## Table of Contents
1. What we’ll build
2. Tools and Technologies Used
3. Creating and Importing a Project
4. Packaging Structure
5. Configuring MySQL Database
6. Create a Domain Class - User.java
7. Creating UserRepository 
8. Create ResourceNotFoundException Custom Exception
9. Creating UserController(Contains REST APIs)
10. Running the Application
11. Test Using Postman Client

## 1. What we’ll build
We are building a simple Spring MVC web application and Thymeleaf as a view.

Output:
Create HTML page using Thymeleaf which displays a list of users from MySQL database.
## 2. Tools and Technologies Used
* Spring Boot - 2.0.4.RELEASE
* JDK - 1.8 or later
* Spring Framework - 5.0.8 RELEASE
* Hibernate - 5.2.17.Final
* Maven - 3.2+
* IDE - Eclipse or Spring Tool Suite (STS)
## 3. Creating and Importing a Project
There are many ways to create a Spring Boot application. The simplest way is to use Spring Initializr at http://start.spring.io/, which is an online Spring Boot application generator.

Look at the above diagram, we have specified following details:
* Generate: Maven Project
* Java Version: 1.8 (Default)
* Spring Boot:2.0.4
* Group: com.companyname
* Artifact: springbootcrudrest
* Name: springbootcrudrest
* Description: Rest API for a Simple User Management Application
* Package Name : com.companyname.springbootcrudrest
* Packaging: jar (This is the default value)
* Dependencies: Web, JPA, MySQL, DevTools

Once, all the details are entered, click on Generate Project button will generate a spring boot project and downloads it.
Next, Unzip the downloaded zip file and import it into your favorite IDE.
