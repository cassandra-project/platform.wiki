The following steps will help you installing the cassandra platform on your system:

1. Install MongoDB on your system. Perhaps the [[Developers-quickstart-guide]] could be of help.
2. Install Tomcat on your system (The platform was developed using Tomcat 7).
  * Make sure that you start Tomcat using Java 7. A solution to accomplish this create a ``setenv.sh`` file in ``CATALINA_HOME`` adding ``JRE_HOME=/path/to/your/java7/installation``. Then make it executable ``chmod 755 setenv.sh``. Check-out http://localhost:8080 to test if Tomcat is working.
3. Download the Cassandra platform bundle (Add link) 
4. Configure the environment variables in web.xml ``mongo.host.address`` and ``mongo.db`` and set them to the MongoDB **host address** and the MongoDB **database name** to use.
5. Build the platform using ``ant``. The [[CASSANDRA Ant]] page describes the specifics of the build process.
6. Optionally one can download a demo MongoDB database for quick-startup and demo purposes and restore it using ``mongorestore``.
7. Start the Tomcat server. (``./startup.sh``)
8. Drop the ``cassandra.war`` file, found in the created ``dist`` directory of the built Cassandra platfrom bundle after using ``ant``, in the webapps directory of the tomcat installation. The war archive will self-extract and create the webapp directory.
9. Go to http://localhost:8080/cassandra and enjoy!
10. To shutdown Tomcat: ``./shutdown.sh``

