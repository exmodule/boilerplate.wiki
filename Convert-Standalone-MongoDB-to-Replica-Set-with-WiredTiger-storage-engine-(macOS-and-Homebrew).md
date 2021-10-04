If you want to take advantage of MongoDB Change Streams (which will allow an event to be fired whenever a collection is modified instead of polling the database for changes), you need to change your MongoDB instance to a Replica Set. Here is the full process using the Terminal.

I am using a local installation of MongoDB 3.6 installed via Homebrew on macOS, but this procedure also works for practically any version, provided that you edit a couple of the commands that I show in the guide.

Install MongoDB command line utilities

Homebrew provides a formula for installing the MongoDB command line utilities that is not installed with the server by default.

    brew tap mongodb/brew 
    brew install mongodb-database-tools
    brew install mongodb-community-shell 

Dump your existing database

    mongodump --out ~/mongobackup 

Create a new folder for the Mongo database to store its files

    mkdir -p /usr/local/var/repl-emagine-data-wiredtiger 

Backup MongoDB configuration file

Now, make a backup of your existing mongodb configuration and create a new mongodb configuration.

    cp /usr/local/etc/mongod.conf /usr/local/etc/mongod.conf.bak 

Edit the MongoDB configuration file

Edit the configuration and modify it to use wiredTiger as the storage engine. This handles issues you may later have with read/write concerns, where some operations require specific read/write concerns (e.g. majority) and will throw errors if your storage engine does not support them. The recommended engine is thus wiredTiger.

    vim /usr/local/etc/mongod.conf 

Pay attention to the storage.dbPath path of the configuration file. This value should match the folder path that you created before.

    systemLog:  
    destination: file  
    path: /usr/local/var/log/mongodb/mongo.log  
    logAppend: true 
    storage:  
    engine: wiredTiger  
    dbPath: /usr/local/var/repl-emagine-data-wiredtiger 
    net:  
    bindIp: 127.0.0.1 
    replication:  
    replSetName: replocal 

Restart MongoDB

Restart the database. Edit the command appropriately if using a different version of MongoDB.

    brew services restart mongodb-community@3.6 

Activate the new Replica Set

Access the new MongoDB instance via the command line:

    mongo 

Initiate a new replica set with replocal as the _id.

    rs.initiate({
      _id: "replocal",
      members: [{_id: 0, host: "127.0.0.1:27017"}] 
    })
    { "ok" : 1 } 

Tip: You may need this replica set name when connecting later using your favorite tool such as Robo 3T (this will be the Replica set name field)

It will tell you that you are secondary, but you will soon be promoted to primary:

    replocal:PRIMARY> rs.status() 

Confirm that your MongoDB Replica Set is using the WiredTiger storage engine

Run in mongo CLI:

    replocal:PRIMARY> db.serverStatus().storageEngine 

You should get this:

    {
        "name" : "wiredTiger",
        "supportsCommittedReads" : true,
        "readOnly" : false,
        "persistent" : true
    } 

Exit the CLI

    replocal:PRIMARY> exit 

Restore database

Restore your database from the dump that you created before.

    mongorestore ~/mongobackup 

Go for a looooong coffee ☕️ and come back.

Delete database dump

Do not forget to delete the dump after you are sure that everything is correctly restored.

    rm -rf ~/mongobackup 

Sources / Credits

1. “Setup MongoDB on localhost as Replica Set”
2. “Change Standalone to WiredTiger”

Reference : [https://silvae86.github.io/2021/03/04/migrate-mongodb-from-single-to-replicaset/](https://silvae86.github.io/2021/03/04/migrate-mongodb-from-single-to-replicaset/)
