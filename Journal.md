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

## [Auto Increment ID](N/)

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
 

## User Table Implementation
#### steps
1. Create table
2. Implement auto-increment
3. Implement create new user server procedure
4. Implement create new user client procedure

#### Create table

    use space1999
    db.users.insert({ _id: 1, name: "Jim" })

#### Implement auto-increment

##### Install Mongo PHP Support

The PHP driver consists of two components, the MongoDB extension and library.

The extension provides a low-level API and mainly serves to integrate libmongoc and libbson with PHP.



* [MongoDB PHP Driver](https://docs.mongodb.com/drivers/php/)
* [Installing the MongoDB PHP Driver with PECL](https://www.php.net/manual/en/mongodb.installation.pecl.php)
* [Installation of PECL extensions](https://www.php.net/manual/en/install.pecl.php)
* [How to Install the MongoDB PHP Driver (Extension) on CentOS 6](https://www.liquidweb.com/kb/how-to-install-the-mongodb-php-driver-extension-on-centos-6/)
* [Install MongoDB driver in Cent os 7 with php7.1](https://stackoverflow.com/questions/46276978/install-mongodb-driver-in-cent-os-7-with-php7-1)
* [Download Composer](https://getcomposer.org/download/)

    dnf install php-pear php-devel
    pecl channel-update pecl.php.net
    pecl install mongo
      pecl/mongo requires PHP (version >= 5.3.0, version <= 5.99.99), installed version is 7.2.24
    pecl install mongodb
      You should add "extension=mongodb.so" to php.ini
    echo "extension=mongodb.so" >> /etc/php.d/40-mongodb.ini
    php create_user.php
      PHP Warning:  Cannot load module 'mongodb' because required module 'json' is not loaded in Unknown on line 0


https://docs.mongodb.com/drivers/php/

    php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
    php -r "if (hash_file('sha384', 'composer-setup.php') === '8a6138e2a05a8c28539c9f0fb361159823655d7ad2deecb371b04a83966c61223adc522b0189079e3e9e277cd72b8897') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
    php composer-setup.php
    php -r "unlink('composer-setup.php');"
    mv composer.phar /usr/local/bin/composer

###### examples
    $collection = $client->space1999->users;
    $result = $collection->insertOne( [ '_id' => 2, 'name' => 'Mark' ] );
    db.users.remove({"name" : "Mark"})
    db.users.deleteOne({"name" : "Mark"})
    db.users.find()


## Mongo Stored Javascript is Garbage

This
    $result = $table->insertOne( [ '_id' => 'nextid("users")', 'name' => 'Kirk' ] );
produces this:
    { "_id" : "nextid(\"users\")", "name" : "Kirk" }

* Stored Javascript cannot work with "Shards"
* Stored Javascript cannot work with SELinux
* Stored Javascript is not fast

# 2020-08-24
* create_user.php implemented
* cleared commands
* getusers.php implemented
* create_game.php implemented
* login.php implemented

#2020-08-26
* After powerloss, needed to "reset" windows 10, and troubleshoot mongod SELinux issue
* Implemented joingame.php
  - https://docs.mongodb.com/php-library/v1.2/reference/method/MongoDBCollection-updateOne/
  - [MongoDB\Model\BSONArray](https://docs.mongodb.com/php-library/v1.2/reference/bson/)
  - starting to use doxygen comments

#2020-08-27
* Unity was receiving empty results from joingame.php. No errors in Unity.  However when I checked the httpd access log, I saw the server was returning error 500.  The PHP script had a syntax error.  TIL, a PHP syntax error and 500 response are not unity errors. I should check the HTTP response code and not assume an error was returned
* getgame.php
* getuser.php
* php unittest for getgame and getuser

## Start Game
How do I transition from a game seeking players to actually starting a game?  These activities must be implemented:
* Owner commands "start game"
* Server verifies suitable users are available to actually start the game
* The game state for users changes from "seeking players/start pending" to "waiting for your startup information" and "play confirmation"
* Once all players have confirmed availability, an official start time is recorded.  Game needs to now collect start turn or 1st turn
### Future steps
* Random positions (players) are distributed to the users
* Start Notifications are sent to all users, including game parameters and their position, and how to proceed
* Game starts once all players have confirmed willingness to proceed
* Confirmation might include setup information (ship purchases, tech purchases). Not in minimal game!
* Ignore start turn and ship/tech purchases for minimal game
* Ignore confirmations for minimal game

### Game Statuses
1) open - game created and filling roster [created set].   Invites can be sent
1a) closed - game awaiting invited player joins. Invites can be sent
2) starting - game started [started set] and awaiting confirmation from all players.  Not too late to replace players with inactives
3) active - game running
4) finished - game won/drawn
5) expired - game deadline exceeded
6) archived - game removed from active lists

# 2020-09-02
* refactor php code
* complete test suite
* drive test suite with test-database
* getturn(): 
  - [ ] related-use-cases
  - [ ] data-structures
  - [ ] mongo-document
  - [ ] php-inc
  - [ ] php-interface
  - [ ] unity-data-structures
  - [ ] unity-cli
  - [ ] unity-gui