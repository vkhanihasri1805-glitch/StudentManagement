Student Management System

This is a simple Java application developed
to demonstrate Jenkins Continuous Integration.

Features:
1. Display student details.
2. Calculate student results.
3. Execute test cases using JUnit.
4. Build the application using Maven.

## Jenkins

Create a Jenkins Pipeline job and set the repository URL.
Jenkins will use the included `Jenkinsfile` to run `mvn clean test`
and publish the JUnit test results.

The Jenkins agent needs Java 21 and Maven available on `PATH`.