Once you are ready to deploy Study Tracker to a remote host, you can follow these instructions. Be sure that you have a running MongoDB-compatible database environment and that you have properly formatted the `application.properties` file for configuring your instance. These instructions will assume that you are using a release build `.war` file, found in the Study Tracker repository.

## Linux Host

1. Create a directory for the application to run. For example, `/opt/study-tracker`.
2. Copy the `.war` file and your `application.properties` file to this directory.
3. If you have a PNG-formatted logo image you'd like to use for your instance, create the following subfolders and place your file at the path: `/opt/study-tracker/static/images/logo.png`
4. Run the application:
  ```bash
  nohup java -jar study-tracker.war --spring.resources.static-locations=classpath:/static,file:/opt/study-tracker/static > study-tracker.log
  ```