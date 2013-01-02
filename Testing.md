##Setup

In "resources" there is a dataset.zip file which needs to be unzipped into the current directory before testing. This contains the datasets used during ncSOS testing.

Also in the "resources" folder, there is a file that is used to configure the tests and which directories are used during testing. "tests_config.xml" contains a set of directory locations used by the tests for input/output xml locations. They are outlined below:

```
<examples>
  <outputDir></outputDir>
</examples>
```
This details where the tests should write their example outs. These are example xmls that are checked for accuracy and to be used for demonstration purposes.

```
<getCaps>
  <outputBase></outputBase>
  <tomcatLocation></tomcatLocation>
  <projectDir></projectDir>
</getCaps>
```
These are used for testing the Get Capabilities request in ncSOS. "outputBase" is the location where the test output will be written, "tomcatLocation" is the local directory of an installed apache-tomcat server (used for caching test purposes), "projectDir" is the top-most directory of the project.

```
<getObs>
  <outputBase></outputBase>
<getObs>
```
Used for Get Observation request testing in ncSOS. "outputBase" is used as in getCaps, as a directory for writing out test output.

```
<getObsGrid>
  <outputBase></outputBase>
  <projectDir></projectDir>
</getObsGrid>
```
Used for Get Observation request testing for GRID data in ncSOS. "outputBase" and "projectDir" are detailed above.

```
<describeSensor>
  <outputDir></outputDir>
  <projectDir></projectDir>
</describeSensor>
```
Used for Describe Sensor request testing in ncSOS. "outputDir", though not spelled the same - in an attempt to be different - is used exactly as "outputBase".

```
<describeNetwork>
  <outputDir></outputDir>
  <projectDir></projectDir>
</describeNetwork>
```
Used for Describe Sensor requests on networks in ncSOS. 0 guesses what "outputDir" and "projectDir" are used for.