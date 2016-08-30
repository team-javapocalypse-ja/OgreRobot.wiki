First you have to run the mvn clean install on the main directory of the project. 
Then:
To run the application on production we need to deploy the .war file located in /Robot/WebClient/target into a tomcat web application server, and then run it.

To make it easy for developers we have a second way to running the application fast. from the main path of the project simply run from the command line " java -jar WebClient/target/dependency/webapp-runner.jar WebClient/target/web-client-1.0.war "

The actual branch to  run the demo is demo/feature/ebooks-robot
