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

###### Phases
* m: minimal

### Users

|Phase| fields | Name | Description |
|-|-|-|-|
|m| uid | User ID | 1 ...
|m| uname | User Name
| | email | 
| | avatar | url?

### GAMES

#### JGame Parameters

| phase | fields | Open | Closed | Tournament | Running | Completed | Archived | Notes |
|-|-|-|-|-|-|-|-|-|
|m| gid                   |x|x|x|x|x|x| 1...
| | gname                 |x|x|x|x|x|x| Creator assigns name
|m| uid[] (allows nulls)  |x|filled|filled|x|x|x| may change with replacements
| | creator (uid)         |x|x|x|x|x|x
| | create_timestamp      |x|x|x|x|x|x
| | expire_timestamp      |x|x|x|x|x|x
| | started_timestamp     |x|x|x|x|x|x
| | turnaround_duration   |x|x|x|x|x|x| default: 1 day
| | min_players           |x|x|-|-|-|-
| | max_players           |x|-|-|-|-|-
| | max_turns             |x|x|x|x|-|-
| | random_positions      |x|x|x|-|-|-| randomly assign defend/attack positions to users

#### Game Parameters

|phase| field | description |
|-----|-------|-------------|
| | positions | pid, pname, uid. Position 0 is defender, 1+ are attackers
| | ship_points | build points each player uses to buy ships
| | tech_points | tech points each player uses to buy tech

#### Player Setup Information

| phase | field | setup | running | completed | description
|-------|-------|-------|---------|-----------|------
|m| pid   |x|x|x| 1...
|m| uid   |x|x|x| 1... (can change)
|m| pname |x|x|x| red, blue, ...
| | mtech |x|x|x| maneuver tech level
| | ltech |x|x|x| laser tech level
|m| (vp)  | |x|x| victory points
|m| ready?|x|x|x| is system waiting on response from this player?
| | timeOfLastResponse |x|x|-| date player sent response
| | vacation_days      |-|x|-| number of late days/warnings remaining
| | vote_for_draw      |-|x|-| has player voted for a draw
| | vote_for_kick[]    |-|x|-| have other players voted to kick this player out

#### Ship Setup Information

| phase | field | description |
|-------|-------|-------------|
|m| sid   | 1...
|m| owner | pid
| | class    | 6,9,12
| | modules  | type: laser|cargo|cabin
| | position | x,y,z



#### Ship State (running game)

| phase | field | description |
|-------|-------|-------------|
|m| sid   | 1...
| | name  | ship name (blue-1, blue-2, ...)
|m| owner | pid
| | class        | 6,9,12
|m| modules[]    | type: laser|cargo|cabin, status: ok|destroyed
|m| position     | x,y,z
|m| acceleration | x,y,z
|m| maneuver-hits
|m| warp-hits
|m| power-hits

#### CHART: Ship Classes - Learning Scenario (static table?)

| phase | field | description |
|-------|-------|-------------|
|       | name  | 6-Pod Ship, 9-Pod Ship
|       | cost  | 16, 32
|       | max-warp-hits | 1, 2
|       | max-maneuver-hits | 1, 2 
|       | max-power-hits | 1, 2
|       | acceleration_tech_table | [2,3,4,5], [2,2,3,4]
|       | number_of_cabins        | 4, 5

#### CHART: Laser Range Table

    tohit = lookup(tech, range)

| field | description |
|-------|-------------|
| tech  | 1:[1,2,3,4,5], 2:[2,4,6,8,10], 3:[3,6,9,12,15], 4:[4,8,12,16,20], 5:[5,10,15,10,20]

#### CHART: Pod Destruction Table

purely random.  No table needed

#### CHART: Burn Component Table

Calculated. No table needed

#### CHART: Damage Table

| _id | damage
|-----|--------
| 2   | 1/6 chance for destruction
| 3   | Maneuver Hit
| 4   | Pod
| 5   | Pod
| 6   | Pod
| 7   | Pod
| 8   | Pod
| 9   | Pod
| 10  | Pod
| 11  | Warp Hit
| 12  | Power Hit

#### CHART: Torpedo Damage Table

trivial: 2-7 destroys torpedo.  No chart needed


| field

#### CHART: Pod Classes - Learning Scenario (static table?)
| field | description |
|-------|-------------|
| name  | Cargo, Cabin, Laser
| cost  | 1,2,4

#### CHART: Acceleration Table
| 
