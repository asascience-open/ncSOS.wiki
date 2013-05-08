##Setup

In "resources" there is a dataset.zip file which needs to be unzipped into the current directory before testing. This contains the datasets used during ncSOS testing.

Also in the "resources" folder, there is a file that is used to configure the tests and which directories are used during testing. "tests_config.xml" contains a set of directory locations used by the tests for input/output xml locations. They are outlined below:

```
<testConfiguration>
  <outputDirectory>test-out folder</outputDirectory>
  <tomcatLocation>tomcat folder</tomcatLocation>
  <projectDirectory>project folder</projectDirectory>
</testConfiguration>
```

The elements are pretty self-explanatory.
* outputDirectory is where the test suite will print out the test responses in xml format.
* tomcatLocation is where tomcat is installed locally.
* projectDirectory is where the pom.xml for the ncsos project is location.