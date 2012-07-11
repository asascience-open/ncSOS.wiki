NcSOS adds a OGC SOS service to your existing THREDDS server.

_You will need a working THREDDS installation of a least **4.3** to run NcSOS_.

## Installation
1. Download ncSOS
2. Extract ncSOS zip into a local directory
3. Copy the ncSOS.jar into your $TOMCAT_HOME/webapps/thredds/WEB-INF/lib directory.
4. Copy the sos-servlet.xml configuration file into the $TOMCAT_HOME/webapps/thredds/WEB-INF directory.
5. Add two new servlet mappings to your $TOMCAT_HOME/webapps/thredds/WEB-INF/web.xml file:
    ```xml
    <servlet>
        <servlet-name>sos</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    ```
    ```xml
    <servlet-mapping>
        <servlet-name>sos</servlet-name>
        <url-pattern>/sos/*</url-pattern>
    </servlet-mapping>
    ```

6. Add the following service definition to enable SOS in your THREDDS catalog XML files:
    ```xml
    <service name="sos" serviceType="SOS" base="/thredds/sos/" />
    ``` 

7. Restart the web application server.


## Supported Datasets

## Supported Output Formats
* OOSTethys SWE ("text/xml; subtype='om/1.0.0'")
* IOOS SWE (WIP) (?)

## Function Diagram
* [Function Diagram](https://github.com/asascience-open/ncSOS/wiki/Function-Diagram)