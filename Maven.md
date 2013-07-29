***

<table border="0">
<tr>
<td>
1. <a href="#installation">Installation</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;a. <a href="#installation.maven">Maven Installation</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;b. <a href="#installation.libs">External Libraries</a> <br />
2. <a href="#building">Building And Packaging</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;a. <a href="#building.thredds">Building For Thredds</a> <br />
3. <a href="#testing">Testing</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;a. <a href="#testing.configuration">Configuration</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;b. <a href="#testing.running">Running</a> <br />
4. <a href="#deploying">Deploying</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;a. <a href="#deploying.sonatype">Deploying For Sonatype</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;b. <a href="#deploying.sonatype2">Deploying For Internal Sonatype</a> <br />
5. <a href="#documentation">Documentation</a> <br />
&nbsp;&nbsp;&nbsp;&nbsp;b. <a href="#documentation.javadoc">Creating Javadocs</a> <br />
</td>
</tr>
</table>

## <a name="installation" />Installation
### <a name="installation.maven" />Steps for Maven installation: <br />

1. [Download Maven](http://maven.apache.org/download.html)
2. [Installation Instructions](http://maven.apache.org/download.html)

### <a name="installation.libs" />Installing external, un-hosted libraries
To include any external libraries that are not hosted by a maven repo, use the following command:
    ```bash
    mvn install:install-file
      -Dfile=<path-to-file>
      -DgroupId=<group-id>
      -DartifactId=<artifact-id>
      -Dversion=<version>
      -Dpackaging=<packaging>
      -DgeneratePom=true
    ```

Where:
* \<path-to-file\> the path to the file to load
* \<group-id\> the group that the file should be registered under
* \<artifact-id\> the artifact name for the file
* \<version\> the version of the file
* \<packaging\> the packaging of the file e.g. jar


## <a name="building" />Building and Packaging

### <a name="building.thredds" />Building For Thredds
To build the ncSOS-\<version\>.jar you can use the following Maven command:

`mvn clean package -DskipTests`

As is implied, this will skip all of the sos tests and go directly to building a new jar. Tests need to be set up (code change) in order to properly run on each individual computer and broken tests will prevent Maven from fully building the target jar. The tests also can take a long time to run (close to 10 minutes), so it is recommended that you run the tests individually from packaging the jar. See below for how to setup the tests to run on a computer.


## <a name="testing" />Testing

### <a name="testing.configuration" />Configuration
See [Test Setup](https://github.com/asascience-open/ncSOS/wiki/Testing)

### <a name="testing.running" />Running Tests
To run the tests you can run the Maven command below

`mvn test`

If you want to run a single test, for example SOSgetCapsTest.java, use the following Maven instruction

`mvn test -Dtest=SOSgetCapsTest.java`

Another useful option is the `-X` option which will print out debug logging. If this option is used, it is recommended to pipe the output to a text file (windows example):

`mvn test -X > test_output.txt 2>&1`

(The `2>&1` pipes stderr to stdout, which will be printed to the file).

In addition to the output of the tests, surefire creates reports in the `/target/surefire-reports` folder that will hold specific failures and errors for each test run.

## <a name="deploying" />Deployment

NcSOS is hosted on [ASA's Nexus](http://geo.asascience.com/nexus).  To deploy, edit your $HOME/.m2/settings.xml file to include the username/password for deployment.

```xml
<servers>
  <server>
    <id>asa-sonatype-nexus-snapshots</id>
    <username>user</username>
    <password>pass</password>
  </server>
</servers>
```

## <a name="documentation" />Documentation

### <a name="documentation.javadoc" />Generating Javadocs

Generating javadocs with maven is straightforward. Make sure that the pom.xml has the following set of tags defined:
    ```xml
    <reporting>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-javadoc-plugin</artifactId>
                <version>2.4</version>
                <configuration>
                    <aggregate>true</aggregate>
                    <quiet>true</quiet>
                </configuration> 
            </plugin>
        </plugins>
    </reporting>
    ```

With the preceeding in place then simply run `mvn javadoc:javadoc` to generate the javadocs for the project. (It is recommended you 'clean' before generating the javadocs).