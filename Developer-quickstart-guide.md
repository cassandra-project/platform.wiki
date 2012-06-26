The [[Developer quickstart guide]] contains the initial steps to get up to speed with the development environment used in the CASSANDRA project.

# Development Tools

The development tools used in this guide are:
* Eclipse 3.7.2
* Apache Tomcat 7
* MongoDB
* github

The operating system is assumed to be Ubuntu Linux.

# Tomcat
The first step is to install tomcat. In Ubuntu:

     sudo apt-get install tomcat7

In general one can start and stop the tomcat7 service by issuing the following commands in terminal:

     sudo service tomcat7 start
     sudo service tomcat7 stop

The tomcat7 binaries directory is:

     /usr/share/tomcat7

Tomcat7 directories are also found in:

     /etc/tomcat7/
     /var/lib/tomcat7

After starting Tomcat, go to [[http://localost:8080]] in your browser to get information about your current installation paths. Since we will use Tomcat via Eclipse, the only path we need to know is the binaries path. The other paths will be needed for production purposes only, or for developers that do not want to develop via Eclipse. For more information one can read the [[Tomcat & Eclipse official FAQ | http://wiki.eclipse.org/WTP_Tomcat_FAQ]].

# MongoDB
Step one is to install MongoDB in Ubuntu:

     sudo apt-get install mongodb

Again starting and stopping the service:

    sudo service mongodb start
    sudo service mongodb stop

One can play with the interactive shell of MongoDB using the command:

    mongo

# Eclipse
##Install the Web Tools

##Install Egit
Egit does not support --no-ff so use it to put the source into Eclipse but then use the console according to the daily grind found in [[Developers Guidelines]] or make pull-requests.

## Configure Tomcat
According to the official FAQ check out this question to see how tomcat is used with eclipse.

# GitHub and Eclipse

Check out the project with Egit
Check out the project console and import?!

Run on Server

# Testing

Use the test scripts to know that everything is OK.


