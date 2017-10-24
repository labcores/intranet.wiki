<hr>

# MongoDB Configuration on LabCORES
<p>LabCORES has a MongoDB service running locally on our project server / experiments workstation, Motumbo. The linux daemon is installed by the following structure: [Install MongoDB Community Edition on Ubuntu.](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)<p>

## The Version
<p>The version is 3.4.9 **and** supports WiredTiger [Storage Engines](https://docs.mongodb.com/manual/core/storage-engines/).<p>

## The Start
<p>MongoDB must be started within the terminal, with the root user, forcing the instance to use parameters to change default paths of storage and logs. This is a internal initiative to prevent disk running out of space and to organize better the data.<p>

<p>`/usr/bin/mongod --dbpath /data/mongodb --logpath /data/mongodb-log/mongod.log &
`<p>

<p>This is for initial configuration, we are going for a better start process in the future.<p>

<p>The process is running with 2 parameters: dbpath and logpath. Dbpath sets the new folder for the storage files, databases and collections, and logpath sets the directory for daemon process reports.
The structure of files are inside the /data folder:

1. dbpath = /data/mongodb
2. logpath = /data/mongodb-log/mongod.log
<p>

<hr>