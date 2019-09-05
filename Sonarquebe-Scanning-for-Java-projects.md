# Sonarquebe Scanning for Java projects
The following describes how to use sonarqube to scan the source code. 
We describe the integration within a cd/ci pipeline in jenkins and don't use a standalone scanner.

## Setup
1. Create a "sonar.project.properties" file in the project root directory. This file will be used to configure the sonarqube scanner and the representation on the server. The following listing shows possible values, for further information about other entries, see [sonar documentation](https://docs.sonarqube.org/latest/):
```properties
# This key must be unique. It is used to identify the project.
sonar.projectKey=ms:fae-service-discovery

# The project name and version will be displayed at the UI of the sonar server.
sonar.projectName=FAE-Service-Discovery
sonar.projectVersion=0.1

# Improves the performance of the code analysis
sonar.dynamicAnalysis=reuseReports

# Path to the source files of the project. The path is relative to the sonar-project.properties file. Replace "\" by "/" on Windows.
sonar.sources=./src
sonar.java.binaries=./target

# Encoding of the source code. Default is default system encoding
sonar.sourceEncoding=UTF-8

# ReportPath of Junit results
sonar.junit.reportsPath=target/surefire-reports
# Plugin configuration for scaning of test coverage
sonar.java.coveragePlugin=jacoco
sonar.jacoco.reportPath=target/jacoco.exec
```
2. Use the code scanner plugin of jenkins with in the pipeline definition. The results of the analysis will be published on the server. When creating a new project, a default ruleset would be used to evaluate the analysis. After the first run, you could change the default ruleset and use a specific one.
```groovy
 // This stage executes the source code scanning and send the results to the server.
 stage('Quality Check') {
            sh 'mvn -B -s settings.xml checkstyle:checkstyle'
            jacoco()
            withSonarQubeEnv('SonarQube-Server') {
                sh 'mvn -B -s settings.xml \
                    org.sonarsource.scanner.maven:sonar-maven-plugin:3.6.0.1398:sonar'
            }
        }
        // This stage waits for the result of the quality scan.
        stage("Quality Gate") {
            timeout(time: 1, unit: "MINUTES") {
                def qg = waitForQualityGate()

                if (qg.status == "WARN") {
                    currentBuild.result = "UNSTABLE"
                } else {
                    if (qg.status != "OK") {
                        error "Pipeline aborted due to quality gate failure: ${qg.status}"
                    }
                }
            }
        }
```
3. After running the pipeline you can see your results in the UI of the sonar server.
For ArchiLab this server is: https://sonar.archi-lab.io/projects