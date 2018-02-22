# How to create WAR from scratch
1. create an empty maven project, a folder structure will be created like this
    ```
    springmvc-sandbox
        |- src
            |- main
                |- java
                |- resources
            |- test
        |- pom.xml
    ```
1. add a new folder `webapp` under `main` because this is [standard layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html) 
1. a `war` must have `web.xml`, so add a minimal `web.xml` in `webapp/WEB-INF`, now your project will look like this:
    new folder structure
    ```
    springmvc-sandbox
        |- src
            |- main
                |- java
                |- resources
            |- test
            |- webapp
                |- WEB-INF
                    |- web.xml
        |- pom.xml
    ```
    web.xml
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <web-app version="3.0" xmlns="http://java.sun.com/xml/ns/javaee"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd">
        <display-name>springmvc-sandbox</display-name>
    </web-app>
    ```
1. add a landing page `index.html` to this web application, without landing page, when user hit the url in the browser, `HTTP 404 not found` will be returned to the user.
    ```
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>springmvc-sandbox</title>
    </head>
    <body>
    <h1>springmvc-sandbox</h1>

    </body>
    </html>
    ```
1. now you have everything you need in the web application, we will proceed to add build tool to make this project a `war` that is deployable to any servlet container eg: Apache Tomcat
1. open and edit pom.xml
1. add `<packaging>war</packaging>`, otherwise the built artifact will be `jar` instead of `war`
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>

        <groupId>com.penguinwan</groupId>
        <artifactId>springmvc-sandbox</artifactId>
        <version>1.0-SNAPSHOT</version>
        <packaging>war</packaging>

    </project>
    ```
1. add `maven-war-plugin`, this is maven plugin that knows how to make `war`. In previous step, the project folder structure was created to follow standard layout, this is done so that `maven-war-plugin` will know where to find web.xml and other web resources, if the folder structure is not created according to convention, you will need extra configuration in the plugin to tell it where to find what.
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>

        <groupId>com.penguinwan</groupId>
        <artifactId>springmvc-sandbox</artifactId>
        <version>1.0-SNAPSHOT</version>
        <packaging>war</packaging>

        <build>
            <finalName>springmvc-sandbox</finalName>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-war-plugin</artifactId>
                    <version>3.2.0</version>
                </plugin>
            </plugins>
        </build>

    </project>
    ```
1. and you are done! Refer to `README.md` for building and deploying this web application
1. if you want to save all these steps, you can simply download `master` which contains minimal `war` to run in servlet container