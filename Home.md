NcSOS adds a OGC SOS service to your existing THREDDS server.

#Table of Contents  
[Installation](#install)  
[Supported Datasets](#datasets)  
[Setup for Developers](#developers)  
[Development Roadmap](#roadmap)  

_You will need a working THREDDS installation of a least **4.3.16** to run NcSOS.  More specific or recent THREDDS dependencies will be described in the [release notes](https://github.com/asascience-open/ncSOS#changelog) or below in the [installation section](#install)._ 


<a name="install"/>
# Installation
1. If you are upgrading to a new version of ncSOS then delete the current ncSOS version from the `$TOMCAT_HOME/webapps/thredds/WEB-INF/lib` directory.
2. If you are **upgrading from a version pre RC9** then
   *  Delete the sos-servlet.xml configuration file from the $TOMCAT_HOME/webapps/thredds/WEB-INF directory.
   *  Remove the following two sos servlet mappings from the $TOMCAT_HOME/webapps/thredds/WEB-INF/web.xml file:
     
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
3. <a href="https://github.com/asascience-open/ncSOS/releases/download/v1.0/ncSOS-1.0.zip">Download ncSOS-1.0.zip (v1.0)</a>
4. Extract `ncSOS-1.0.zip` into a local directory
5. Copy the `ncSOS-1.0.jar` into your `$TOMCAT_HOME/webapps/thredds/WEB-INF/lib` directory.
6. Add the following service definition to enable SOS in your THREDDS catalog XML files:
    ```xml
    <service name="sos" serviceType="SOS" base="/thredds/sos/" />
    ``` 
7. Restart the web application server.

Alternatively, you can download a THREDDS war file that is pre-setup with NcSOS (bypassing the above installation steps) <a href="https://github.com/downloads/asascience-open/ncSOS/thredds.war">here</a>.


## Aggregation of netCDF Datasets

_See the [known issues](https://github.com/asascience-open/ncSOS#known-issues) for a note on NCML aggregation problems._

Aggregated netcdf files can be served through the catalog by using NCML. NcML is an XML representation of netCDF metadata, more information on NCML can be found at the unidata website [here](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/). In short NCML aggregation offers a seemless view and data access across multiple netcdf files.

Unidata also offers a Basic NCML tutorial [here](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/v2.2/Tutorial.html), with a tutorial geared towards NCML aggregation [here](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/v2.2/Aggregation.html). There are a number of different methods for agreegating Netcdf data through NCML, it is suggest that you read the above tutorials, particually the NCML agreegation one, and decide the best method for aggregating your data.


A simple example aggregation, using a simple union can be seen below. The example implemention outlines some of the steps you should take.

1) identify how you are going to aggregate your netcdf data (in this example taken from Unidata's [NCML aggregation page](https://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/v2.2/Aggregation.html#joinExisting) we are using an aggregation on an existing dimension named "time", this might be a typical approach for the aggregation of time series files.

2) generate an NCML file using a text editor, something like this...

 ```xml
<netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
  <aggregation dimName="time" type="joinExisting">
    <netcdf location="jan.nc" />
    <netcdf location="feb.nc" />
  </aggregation>
</netcdf>
 ```
 
In the NCML file we can see the dimension we what to join on ("time"), and the netcdf files we are aggregating together ("jan.nc", "feb.nc"). We could now open this NCML files in something like toolsui (toolsui.jar is a java application available from unidata's website, great for viewing netcdf files)

3) With the NCML file generated we just need to add it to the THREDDS catalog, this can be done the same as any other netcdf dataset.

<a name="datasets"/>
# Supported Datasets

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
        <td>Many Points</td>
        <td>PointFeatureCollection</td>
        <td>Many Points</td>
    </tr>
    <tr>
        <td>Profile</td>
        <td>ProfileFeature</td>
        <td>Profile</td>
    </tr>
    <tr>
        <td>Many Profiles</td>
        <td>ProfileFeatureCollection</td>
        <td>Many Profiles</td>
    </tr>
    <tr>
        <td>Timeseries</td>
        <td>StationTimeSeriesFeature</td>
        <td>Timeseries</td>
    </tr>
    <tr>
        <td>Many Timeseries</td>
        <td>StationTimeSeriesFeatureCollection</td>
        <td>Many Timeseries</td>
    </tr>
    <tr>
        <td>TimeseriesProfile</td>
        <td>StationProfileFeature</td>
        <td>TimeseriesProfile</td>
    </tr>
    <tr>
        <td>Many TimeseriesProfiles</td>
        <td>StationProfileFeatureCollection</td>
        <td>Many TimeseriesProfiles</td>
    </tr>
    <tr>
        <td>Trajectory</td>
        <td>TrajectoryFeature</td>
        <td>Trajectory</td>
    </tr>
    <tr>
        <td>Many Trajectories</td>
        <td>TrajectoryFeatureCollection</td>
        <td>Many Trajectories</td>
    </tr>
    <tr>
        <td>TrajectoryProfile</td>
        <td>SectionFeature</td>
        <td>Trajectory with a profile of data (ranging Z) at each point</td>
    </tr>
    <tr>
        <td>Many TrajectoryProfiles</td>
        <td>SectionFeatureCollection</td>
        <td>Many Trajectories with a profile of data (ranging Z) at each point</td>
    </tr>
</table>


## Compatible Templates

Working NetCDF templates for all types of the CF-1.6 Discrete Sampling Geometries are available for reference when creating files for NcSOS to serve.  Each of these templates aligns with a corresponding CF-1.6 example.  Each template folder has a description of the type of data used in each file and when to use such an encoding.

### [CF-1.6 Point](http://cf-pcmdi.llnl.gov/documents/cf-conventions/1.6/cf-conventions.html#idp8294224)
One or more parameters measured at a point in time and space.

**Example:**  You went out on a boat one day and measured a few parameters.  Some unrelated time in the future, you went out to a completely different point and measured a few parameters.  The measurements have nothing in common.  This could be represented as a CF-1.6 Point dataset containing two points.

**Templates:** https://github.com/asascience-open/CFPointConventions/tree/master/point

### [CF-1.6 TimeSeries](http://cf-pcmdi.llnl.gov/documents/cf-conventions/1.6/cf-conventions.html#time-series-data)
One or more parameters measured at a point space with varying time.

**Example:**  Two wind sensors measuring wind speed and wing gust every 6 minutes for a year.  The sensors did not move from their geographic location during the year.  This could be represented as a CF-1.6 Timeseries dataset containing two 'stations'.

**Templates:** https://github.com/asascience-open/CFPointConventions/tree/master/timeSeries

### [CF-1.6 TimeSeriesProfile](http://cf-pcmdi.llnl.gov/documents/cf-conventions/1.6/cf-conventions.html#idp8405568)
A set of data points along a vertical line.

**Example:** The timeseries produced from bottom mounted ADCP.

**Templates:** https://github.com/asascience-open/CFPointConventions/tree/master/timeSeriesProfile

### [CF-1.6 Trajectory](http://cf-pcmdi.llnl.gov/documents/cf-conventions/1.6/cf-conventions.html#idp8377728)
A set of data points along a 1D curve in time and space.

**Example:** A glider moving through the water column in the x,y, and z dimentions, and taking readings at its location.

**Templates:** https://github.com/asascience-open/CFPointConventions/tree/master/trajectory

### [CF-1.6 TrajectoryProfile](http://cf-pcmdi.llnl.gov/documents/cf-conventions/1.6/cf-conventions.html#idp8438928)
Profiles taken along a trajectory.

**Example:** A glider moving through the water column in the x,y, and z dimentions, making water column profiles as it moves.

**Templates:** https://github.com/asascience-open/CFPointConventions/tree/master/trajectoryProfile

## Will my dataset work?

If you already have your dataset in a THREDDS server, you can test if it will work with NcSOS by using the ToolsUI program from the NetCDF-Java library.  You can Webstart the ToolsUI application here: [ToolsUI JNLP Webstart](http://www.unidata.ucar.edu/software/netcdf-java/v4.3/webstart/netCDFtools.jnlp).

Enter your OPeNDAP Data endpoint from THREDDS 
![OPeNDAP Link](http://i.imgur.com/O3YkY.png)

Into the ToolsUI FeatureTypes / PointFeature tab and press enter:
![Enter DAP URL into ToolsUI](http://i.imgur.com/EYHQg.png)

If you see a row of data here, you are in good shape so far!

![Working file!](http://i.imgur.com/045z8.png)

![Clicking through rows!](http://i.imgur.com/jTCYE.png)



# Supported Output Formats
### IOOS SWE (text/xml;schema="om/1.0.0/profiles/ioos_sos/1.0")

#### GetCapabilities
* **[All](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SOS-GetCapabilities.xml)**

#### DescribeSensor
* **[Network sensorML1.0.1](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SML-DescribeSensor-Network.xml)**
* **[Station sensorML1.0.1](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SML-DescribeSensor-Station.xml)**


#### GetObservation
All SWE output templates are wrapped in an [O&M 1.0 wrapper](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/OM-GetObservation.xml)
* **[TimeSeries om1.0.0](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SWE-MultiStation-TimeSeries.xml)**
* **[TimeSeries om1.0.0 with quality flags](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SWE-MultiStation-TimeSeries_QC.xml)
* **[TimeSeriesProfile om1.0.0, single station](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SWE-SingleStation-TimeSeriesProfile.xml)**
* **[TimeSeriesProfile om1.0.0, single station, with quality flags](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SWE-SingleStation-TimeSeriesProfile_QC.xml)**
* **Profile om1.0.0** is a degenerate case of TimeSeriesProfile with only one time step

### OOSTethys SWE ("text/xml; subtype='om/1.0.0'")

#### GetCapabilities
* **[Grid](https://github.com/asascience-open/ncSOS/blob/master/examples/GetCapabilities-Grid-om1.0.0.xml)**
* **[Profile](https://github.com/asascience-open/ncSOS/blob/master/examples/GetCapabilities-Profile.xml)**
* **[TimeSeries](https://github.com/asascience-open/ncSOS/blob/master/examples/GetCapabilities-TimeSeries.xml)**
* **[TimeSeriesProfile](https://github.com/asascience-open/ncSOS/blob/master/examples/GetCapabilities-TimeSeriesProfile.xml)**
* **[Trajectory](https://github.com/asascience-open/ncSOS/blob/master/examples/GetCapabilities-Trajectory.xml)**
* **[TrajectoryProfile (Section)](https://github.com/asascience-open/ncSOS/blob/master/examples/GetCapabilities-Section.xml)**

#### DescribeSensor
* **[Grid sensorML1.0.1](https://github.com/asascience-open/ncSOS/blob/master/examples/DescribeSensor-Grid-sensorML1.0.1.xml)**
* **[Profile sensorML1.0.1](https://github.com/asascience-open/ncSOS/blob/master/examples/DescribeSensor-Profile-sensorML1.0.1.xml)**
* **[Sensor sensorML1.0.1](https://github.com/asascience-open/ncSOS/blob/master/examples/DescribeSensor-Sensor-sensorML1.0.1.xml)**
* **[TimeSeries(Profile) sensorML1.0.1](https://github.com/asascience-open/ncSOS/blob/master/examples/DescribeSensor-TimeSeries-sensorML1.0.1.xml)**
* **[Trajectory sensorML1.0.1](https://github.com/asascience-open/ncSOS/blob/master/examples/DescribeSensor-Trajectory-sensorML1.0.1.xml)**
* **[TrajectoryProfile (Section) sensorML1.0.1](https://github.com/asascience-open/ncSOS/blob/master/examples/DescribeSensor-Section-sensorML1.0.1.xml)**

#### GetObservation
* **[Grid om1.0.0](https://github.com/asascience-open/ncSOS/blob/master/examples/GetObservation-Grid-om1.0.0.xml)**
* **[Profile om1.0.0](https://github.com/asascience-open/ncSOS/blob/master/examples/GetObservation-Profile-om1.0.0.xml)**
* **[TimeSeries om1.0.0](https://github.com/asascience-open/ncSOS/blob/master/examples/GetObservation-TimeSeries-om1.0.0.xml)**
* **[TimeSeriesProfile om1.0.0](https://github.com/asascience-open/ncSOS/blob/master/examples/GetObservation-TimeSeriesProfile-om1.0.0.xml)**
* **[Trajectory om1.0.0](https://github.com/asascience-open/ncSOS/blob/master/examples/GetObservation-Trajectory-om1.0.0.xml)**
* **[TrajectoryProfile (Section) om1.0.0](https://github.com/asascience-open/ncSOS/blob/master/examples/GetObservation-Section-om1.0.0.xml)**

<a name="developers"/>
# Setup for Developing ncSOS
* [Maven Installation/Use](http://github.com/asascience-open/ncSOS/wiki/Maven)
* [Testing Setup](http://github.com/asascience-open/ncSOS/wiki/Testing)

<a name="roadmap"/>
# Development Roadmap  
## Current (RC8)
* IOOS [Milestone 1.0](https://code.google.com/p/ioostech/source/browse/#svn/trunk/templates/Milestone1.0) SWE output for [GetCapabilities](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/OM-GetObservation.xml), DescribeSensor ([Network](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SML-DescribeSensor-Network.xml), [Station](https://code.google.com/p/ioostech/source/browse/trunk/templates/Milestone1.0/SML-DescribeSensor-Station.xml)), and GetObservation (TimeSeries, TimeSeriesProfile).

## 1.0
* Better testing and documentation
* Integration with THREDDS 4.4.1
* Verification of side by side 52North and ncSOS deployments.

## 1.1
* Add GetObservation Trajectory and TrajectoryProfile responses (IOOS SWE Milestone 1.0)
* Add SensorML response for individual sensors 
* Crosswalk SensorML generation with the "platform" variable concepts in the US NODC [netCDF templates](http://www.nodc.noaa.gov/data/formats/netcdf/#templatesexamples).
* Add csv output format
  
## 2.0
* Implement SOS 2.0 specification
* add additional data output formats (CSV, geoJSON)

## Future 
* Support for SOS, SWE, SensorML, and O&M 2.0
* Add kml output format
* Support for HDF5/netCDF4 hierarchical data sets using groups
* coordinate with Unidata to integrate ncSOS into THREDDS development cycle