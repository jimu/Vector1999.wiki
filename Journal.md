# 2020-08-22

## create database

    mysql -uroot -p
    CREATE DATABASE vector1999;
    USE vector1999;
    CREATE USER vector1999 IDENTIFIED BY '*password*';
    GRANT ALL PRIVILEGES ON vector1999.* TO vector1999@'%';
    FLUSH PRIVILEGES;

## create table users

    CREATE TABLE users (uid INT AUTO_INCREMENT PRIMARY KEY,
        uname VARCHAR(16),
        password VARCHAR(32),
        email VARCHAR(64)
    );

## create table games

    CREATE TABLE games (gid INT AUTO_INCREMENT PRIMARY KEY,
        gname VARCHAR(16),
        status INT,             // open, closed, running, 
        data TEXT
    );

# Mongo

## install

- https://phoenixnap.com/kb/install-mongodb-on-centos-8
- https://linuxize.com/post/how-to-install-mongodb-on-centos-8/
- https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/


    sudo vim /etc/yum.repos.d/mongodb-org.repo
    sudo dnf install mongodb-org
    
      [mongodb-org-4.2]
      name=MongoDB Repository
      baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
      gpgcheck=1
      enabled=1
      gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc

    mongo
    use admin
    db.createUser( { user: "root", pwd: "****", roles: [{role: "userAdminAnyDatabase", db: "admin" } ]})



 
## Using

- [list of MongoDB drivers](https://docs.mongodb.com/ecosystem/drivers/)

## Create database
- https://www.quackit.com/mongodb/tutorial/mongodb_create_a_database.cfm

In MongoDB, you create a database by switching to a non-existent database, then inserting data into it.

To switch databases, run the use statement. If the database doesn't already exist, it will be created:

    use space1999

Example: This creates a collection called `artists` and inserts a record

    db.artists.insert({ artistname: "The Tea Party" })
    db.artists.find()
    { "_id" : ObjectId("5780fbf948ef8c6b3ffb0149"), "artistname" : "The Tea Party" }

## Create collection

You can create a collection on the fly when inserting a document (using the insert() method.

You can also create a collection explicitly, using the createCollection() method.

    db.createCollection("producers")

## [Create a Document](https://www.quackit.com/mongodb/tutorial/mongodb_create_a_document.cfm)

MongoDB provides the following three methods for inserting documents into a database:

    insert()
    insertOne()
    insertMany()

db.collectionName.insert({ name: "value" })

Note that MongoDB has created an _id field for the documents. If you don't specify one, MongoDB will create one for you. However, you can provide this field when doing the insert if you prefer to have control over the value of the _id field.

    db.artists.insert({ _id: 1, artistname: "AC/DC" })

    db.artists.insert(
       [
         { artistname: "The Kooks" },
         { artistname: "Bastille" },
         { artistname: "Gang of Four" }
       ]
    )

## [Auto Increment ID](https://docs.mongodb.com/v3.0/tutorial/create-an-auto-incrementing-field/)

# 2020-08-23

## What do I need in this database?

### Users

| Users | Name | Description |
|-|-|-|
| uid | User ID | 1 ...
| uname | User Name
| email | 
| avatar | url?

### Open Games

| GAMES | Open | Closed | Tournament | Running | Completed | Archived | Notes |
|-|-|-|-|-|-|-|-|
| gid                   |x|x|x|x|x|x
| gname                 |x|x|x|x|x|x 
| uid[] (allows nulls)  |x|filled|filled|x|x|x| may change with replacements
| creator (uid)         |x|x|x|x|x|x
| create_timestamp      |x|x|x|x|x|x
| expire_timestamp      |x|x|x|x|x|x
| started_timestamp     |x|x|x|x|x|x
| turnaround_duration   |x|x|x|x|x|x| default: 1 day
| min_players           |x|x|-|-|-|-
| max_players           |x|-|-|-|-|-

