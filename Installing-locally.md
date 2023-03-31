You can install sonarqube locally, using the guide [here](https://thenewstack.io/how-to-install-the-sonarqube-security-analysis-platform/).

To run analysis locally you need to run sonar-scanner in the folder where the spec files are:
Example sonar-project.properties: 

<pre>
sonar.host.url=<url_to_your_sonar_installation>

# must be unique in a given SonarQube instance
sonar.projectKey=test:openapi
# this is the name and version displayed in the SonarQube UI. Was mandatory prior to SonarQube 6.1.
sonar.projectName=OpenAPI plugin tests
sonar.projectVersion=1.1
 
# Path is relative to the sonar-project.properties file. Replace "\" by "/" on Windows.
# This property is optional if sonar.modules is set. 
sonar.sources=.
  
# Encoding of the source code. Default is default system encoding
sonar.sourceEncoding=UTF-8
# Select the language to use for analysis 
sonar.language=openapi

# OpenAPI-specific properties go here
sonar.openapi.path.v2=cloudapiv6.json,auth.json
sonar.openapi.path.v3=*.yaml,*.yml

sonar.login=<user_here>
sonar.password=<password_here>
</pre>


Run `sonar-scanner` in directory where the spec files are.