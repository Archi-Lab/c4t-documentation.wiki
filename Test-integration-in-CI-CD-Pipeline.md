# Test integration in CI/CD Pipeline

This post describes the integration of Java unit and integration test within a Jenkins pipeline.
The testing of the source code is done in a sperate stage within the deployment. The testing stage should be ordered at the start to recognize errors and failures early.

For Java projects, we use maven as our bundler tool. Maven can compile, package the project and run the test classes of our application. Furthermore, plugins can be registered to extends the behavior of maven.

We use two extensions to receive Feedback of the tests and the test code coverage.
 - Maven Surefire Plugin -- The Surefire Plugin is used during the test phase of the build lifecycle to execute the unit tests of an application. It generates reports in two different file formats Plain text files 
 - Jacoco-maven-plugin -- A tool that check the test code coverage for the project, based on the generated reports.

