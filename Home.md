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
1. add a new folder `webapp` under `main` because this is [standard layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html) that `maven-war-plugin` will build. If the structure is not created like this, `maven-war-plugin` that we will be adding in next step will not know where to find web.xml and other web resources, or at least not without adding extra configuration in the plugin.
1. open and edit pom.xml
1.1 add `<packaging>war</packaging>`, otherwise the end result will be `jar` instead of `war`