1. refer to this [page](https://github.com/penguinwan/springmvc-sandbox/wiki/How-to-create-minimal-WAR-from-scratch), do all the steps, except index.html, you don't need landing page
1. add dependencies `servlet-api` in `pom.xml` because you will need to use `HttpServlet`
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        ...  

        <dependencies>
            <dependency>
                <groupId>javax.servlet</groupId>
                <artifactId>servlet-api</artifactId>
                <version>2.5</version>
            </dependency>
        </dependencies>

        <build>
            ...
        </build>

    </project>
    ```
1. create a simple servlet class with just GET
    ```
    package com.penguinwan;

    import javax.servlet.ServletException;
    import javax.servlet.http.HttpServlet;
    import javax.servlet.http.HttpServletRequest;
    import javax.servlet.http.HttpServletResponse;
    import java.io.IOException;

    public class HelloWorldServlet extends HttpServlet {
        @Override
        protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
            resp.setStatus(200);
            resp.getWriter().print("Hello from servlet");
            resp.getWriter().close();
        }
    }
    ```
1. add servlet mapping to web.xml, so that when user hit url `http://xxx/helloworld`, the request will be redirected to HelloWorldServlet
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <web-app version="3.0" xmlns="http://java.sun.com/xml/ns/javaee"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd">
        <display-name>springmvc-sandbox</display-name>

        <servlet>
            <servlet-name>HelloWorldServlet</servlet-name>
            <servlet-class>com.penguinwan.HelloWorldServlet</servlet-class>
        </servlet>

        <servlet-mapping>
            <servlet-name>HelloWorldServlet</servlet-name>
            <url-pattern>/helloworld</url-pattern>
        </servlet-mapping>
    </web-app>
    ```
1. re-build the `war` and redeploy to servlet container
1. open browser, go to `http://localhost:8080/springmvc-sandbox/helloworld`, you will see `Hello from servlet`
1. all these source codes are included in branch `minimal-servlet`