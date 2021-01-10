Once you are ready to deploy Study Tracker to a remote host, you can follow these instructions. Be sure that you have a running MongoDB-compatible database environment and that you have properly formatted the `application.properties` file for configuring your instance. These instructions will assume that you are using a release build `.war` file, found in the Study Tracker repository.

## Linux Host

#### Setup

1. Create a directory for the application to run. For example, `/opt/study-tracker`.
2. Copy the `.war` file and your `application.properties` file to this directory.
3. If you have a PNG-formatted logo image you'd like to use for your instance, create the following subfolders and place your file at the path: `/opt/study-tracker/static/images/logo.png`. If you have a favicon you'd like to use, place it in the `/static` directory as well.

#### Running the Application

The simplest way to run the app is to execute it as a background process and output STDOUT and STDERR to a log file:
```bash
nohup java -jar study-tracker.war --spring.resources.static-locations=classpath:/static,file:/opt/study-tracker/static > study-tracker.log 2>&1 &
```