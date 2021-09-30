## Requirements

- JDK 11+
- Maven 3+
- PostgreSQL
- NPM and Node.JS

## Supported Integrations

### Electronic Laboratory Notebook

- Benchling

### File storage

- Egnyte
- Local filesystem

### Event Management

- AWS EventBridge

## Quick Start

For a rapid build and deployment in development mode, follow the steps below. For production deployment, see the wiki.

1. Make sure you have all requirements installed.
2. Create a new PostgreSQL database.
3. Create a new file, `src/main/resources/application.properties`. Use the
   `application.properties.example` file as a template for filling out the required parameters for
   running the application.
4. Create a new file, `flyway.conf`, using the `flyway.conf.example` file as a template. Fill in
   your database's username, password, and connection URL.
5. Build the application in the following order:

    ```bash
    npm install
    npm run build
    mvn clean package -DskipTests
    ```

6. Run the Flyway plugin to import the Study Tracker database schema and default data:

   ```bash
   mvn -Dflyway.configFiles=flyway.conf flyway:clean flyway:migrate
   ```

7. You can run the application with Maven:

   ```bash
   mvn spring-boot:run 
   ```

   Or, you can execute the packaged WAR file directly:

   ```bash
   java -jar study-tracker.war
   ```
   
## Next steps

For instructions on customizing your Study Tracker application, see the [configuration page](./Configuration). For details about deploying the application in a production environment, see the [Deployment](./Deployment) page.