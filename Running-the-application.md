### Requirements:
- You need to have free ports on 1234 and 1223.
- We support to run this application on Linux, but it can be run on other OS too.  

### Run the application: 
After you clone the repository, open the terminal and go the main directory of the application (The directory that you have access to the main pom.xml). Now run `mvn clean install`. After maven finished run this command on terminal in the same directory, `chmod o+x runApp.sh`. Now you can run the application by typing `./runApp.sh start`
in the same user you can stop the application by writing `./runApp.sh stop`
Go to localhost:1234


