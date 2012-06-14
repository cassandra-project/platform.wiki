Everything needed for a CASSANDRA developer to get started with MongoDB.

# Installation

## Ubuntu

Install via aptitude:

`sudo apt-get install mongodb`

The configuration files are in:

`/etc/mongodb.conf`

There one can locate the _dbpath_ and _logpath_ properties where the database and log files are stored.

Start the service:

`sudo service mongodb start`

Stop the service:

`sudo service mongodb stop`

MongoDB shell access:

`mongo`

# Java

Insert JSON documents via the Java driver: http://www.mkyong.com/mongodb/java-mongodb-convert-json-data-to-dbobject/