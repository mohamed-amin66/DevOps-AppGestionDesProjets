# CI Pipeline Documentation

## Jenkins Pipeline

The project uses Jenkins to automate the Continuous Integration process.

### Pipeline stages

1. Checkout: retrieves the source code from GitHub.
2. Test: executes unit tests using Maven.
3. Build: packages the Spring Boot application.
4. Archive: stores the generated JAR artifact in Jenkins.

## Automatic triggering

A GitHub webhook is configured to notify Jenkins when code is pushed to the main branch.

Jenkins uses the GitHub hook trigger to launch the pipeline automatically.

## Build command

```bash
mvn clean test
mvn package -DskipTests


