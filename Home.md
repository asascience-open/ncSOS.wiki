NcSOS adds a OGC SOS service to your existing THREDDS server.

_You will need a working THREDDS installation of a least **4.3** to run NcSOS_.

## Installation
1. Download ncSOS.zip
2. Extract ncSOS.zip into a local directory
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

NcSOS works with datasets that can be loaded as an ANY_POINT FeatureType using the [NetCDF-Java library](http://www.unidata.ucar.edu/software/netcdf-java/documentation.htm).  A mapping from [CF-1.6 Discrete Sampling Geometries](http://cf-pcmdi.llnl.gov/documents/cf-conventions/1.6/cf-conventions.html#discrete-sampling-geometries) to [NetCDF-Java Point Feature Types](http://www.unidata.ucar.edu/software/netcdf-java/reference/FeatureDatasets/PointFeatures.html) to NcSOS offerings is below.

**Note:** NetCDF-Java added support for the CF-1.6 Discrete Sampling Geometries in version **4.3**.  Any version prior to **4.3** will not work with NcSOS.

<table>
    <tr>
        <th>CF-1.6</th>
        <th>NetCDF-Java</th>
        <th>What NcSOS Offers</th>
    </tr>
    <tr>
        <td>Point</td>
        <td>PointFeature</td>
        <td>Point</td>
    </tr>
    <tr>
        <td>Point</td>
        <td>PointFeatureCollection</td>
        <td>Many Points</td>
    </tr>
    <tr>
        <td>Profile</td>
        <td>ProfileFeature</td>
        <td>Profile</td>
    </tr>
    <tr>
        <td>Profile</td>
        <td>ProfileFeatureCollection</td>
        <td>Many Profiles</td>
    </tr>
    <tr>
        <td>Timeseries</td>
        <td>StationTimeSeriesFeature</td>
        <td>Timeseries</td>
    </tr>
    <tr>
        <td>Timeseries</td>
        <td>StationTimeSeriesFeatureCollection</td>
        <td>Many Timeseries</td>
    </tr>
    <tr>
        <td>TimeseriesProfile</td>
        <td>StationProfileFeature</td>
        <td>TimeseriesProfile</td>
    </tr>
    <tr>
        <td>TimeseriesProfile</td>
        <td>StationProfileFeatureCollection</td>
        <td>Many TimeseriesProfiles</td>
    </tr>
    <tr>
        <td>Trajectory</td>
        <td>TrajectoryFeature</td>
        <td>Trajectory</td>
    </tr>
    <tr>
        <td>Trajectory</td>
        <td>TrajectoryFeatureCollection</td>
        <td>Many Trajectories</td>
    </tr>
    <tr>
        <td>TrajectoryProfile</td>
        <td>SectionFeature</td>
        <td>Trajectory with a profile of data (ranging Z) at each point</td>
    </tr>
    <tr>
        <td>TrajectoryProfile</td>
        <td>SectionFeatureCollection</td>
        <td>Many Trajectories with a profile of data (ranging Z) at each point</td>
    </tr>
</table>


### Compatible Templates

Working NetCDF templates for all types of the CF-1.6 Discrete Sampling Geometries are available for reference when creating files for NcSOS to serve.


### Will my dataset work?

If you already have your dataset in a THREDDS server, you can test if it will work with NcSOS by using the ToolsUI program from the NetCDF-Java library.  You can Webstart the ToolsUI application here: [ToolsUI JNLP Webstart](http://www.unidata.ucar.edu/software/netcdf-java/v4.3/webstart/netCDFtools.jnlp).

Enter your OPeNDAP Data endpoint from THREDDS 
![OPeNDAP Link](http://i.imgur.com/O3YkY.png)

Into the ToolsUI FeatureTypes / PointFeature tab and press enter:
![Enter DAP URL into ToolsUI](http://i.imgur.com/EYHQg.png)

If you see a row of data here, you are in good shape so far!

![Working file!](http://i.imgur.com/045z8.png)

![Clicking through rows!](http://i.imgur.com/jTCYE.png)







## Supported Output Formats
* OOSTethys SWE ("text/xml; subtype='om/1.0.0'")
* IOOS SWE (WIP) (?)

## Function Diagram
* [Function Diagram](https://github.com/asascience-open/ncSOS/wiki/Function-Diagram)