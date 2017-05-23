Welcome to the BrainTracker_API wiki!

# Steps to deploy the Epilepsy API

1.  Clone the Repository
2.  Open Eclipse.
3.  Create a blank dynamic web application in side Eclipse
4.  Copy and paste the code inside WEB-INF from the cloned repository to the newly created repository
5.  Open the [dao.properties](http://dao.properties) file and change the database name and database credentials to your target environment
6.  Create a war file (Right click on the project directory and select export project then select war file)
7.  Copy this war file inside the tomcat webapps directory
8.  Restart tomcat