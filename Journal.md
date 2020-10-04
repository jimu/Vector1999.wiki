# Resources

* [ps ui mockup](https://user-content.gitter-static.net/f50faa828b57dc890f0bbc38423c74e89469673b/68747470733a2f2f692e696d6775722e636f6d2f6e7052573949422e706e67)
* [unity](https://user-content.gitter-static.net/23c6166fecbb082620c5b1106ef941a6ecf06dd6/68747470733a2f2f692e696d6775722e636f6d2f546b486a67386d2e706e67)
* [Vector3 Rules](file:///U:/Vector1999/media/vector3_rules.pdf)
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
  - [x] related-use-cases
  - [ ] data-structures
  - [ ] mongo-document
  - [ ] php-inc
  - [ ] php-interface
  - [ ] unity-data-structures
  - [ ] unity-cli
  - [ ] unity-gui

## Get Turn Use Cases:
  - Owning player fetches a turn from a current game.  server returns partial-data from the most recent turn that has been on this game.  The turn includes feedback for all viewable commands he performed and those not hidden from him by the other players and the turn-generator.  In the case of v99, there is no hidden mechanics so all players see all actions.  
Note:  This suggests that the "turn-generator" could be considered an actor (system) that executes commands just like the players do.  Players execute MOVE and FIRE orders, the system resolves the results of that action.   This works well for the implementation of the playback system:
    - Alpha-1 FIRES at Beta-2 (draw laser), show distance, show to-hit chart, highlight row-column, show-schematic
    - System ROLLS 2 and 6 = 8, highlight result cell (hit), draw explosion on Beta-2 3D ship, show damage-type chart, highlight row-column, show Beta-2 schematic
    - System ROLLS 3 and 4 = 7, highlight result cell (pod), show pod chart, highlight row-column, highlight pods on Beta-2 schematic
    - System ROLLS 1 and 2, highlight result cell (pod-2), update pod on Beta-2 schematic with animation
    - Close chart and schematic. show next command
  - TICKLE Spectator fetches a replay game.  server returns complete-data from game and all turns. Then as above, but turn track indicator shows current player if appropriate
  - TICKLE Owning player rewinds game to previous turns.  Server returns missing turns. playback as above, but keep playback as a process that minimizes turn boundaries if appropriate (laser squad nemesis did not pause between 10-second turn intervals)
  - TICKLE Owning player set up phase. Purchase tech, design ships, place ships

### minimal-implementation
  - All the above activities can be command line displays.  user can walk through turn-replay by using Next command, start replay one turn back by using prevturn command, so I should implement Next, Prev, NextTurn, PrevTurn, Rewind, and ForwardToEnd/Current/Exit-Replay
  - Even more minimal is just returning the replay json data.  The dev-user can interpret the results from that.

### Get Turn data-structures
  - Minimal imp must show turn results including die rolls.  Just displaying next turn results without context isn't sufficient to represent minimal gameplay.  We need to show how we got there. For example, was the ship destroyed by rolling 1-1-1 or by losing all it's pods?

#### Initial GetTurn
  - Contains no replay
  - Contains ships and players, except players are attached to game itself?
  - Data needed for Setup turn report
    - Player information (user data could be hidden if anonymous game), So Red with 0 vp, Blue with 0vp, [Green with 0vp...]
      - pid, pname, pcolor, [uid, uname (for this turn)].
    - Player.name: see [Design-Player Representation](https://github.com/jimu/Vector1999/wiki/Design-Document#Player-Representation)
  - getgame returns game.name game.players:[]  (should be game.users since these are uids)
  - getturn(gid,uid) === getturn(gid,uid,-1) where -1 indicates last turn and 0 indicates setup turn:
    - players[]
      - pid
      - uid
      - pname (e.g., default: "KBell", custom: Churchhill)
      - ptitle (e.g., "England", later "England (eliminated)")
    - beginning gamestate
      - ships[]: owner, position, velocity, state
      - players[]: uid, vp, pname, ptitle
      - actions[]
    - ending gamestate
      - ships[]: owner, position, velocity, state
      - players[]: uid, vp, pname, ptitle
      ending gamestate *should* be identical to beinning-gamestate + actions.  However, it should differ in:
      - it might be pruned by eliminating:
        - dead ships
        - all actions[]
#### example getturn json response
##### turn 0 (setup)
```
{result: ok,
   game: {_id: 1, owner: 1, status: ACTIVE, players:[1,2],
   turn: {
     _id: {alsdfjalfd},
     gid: 1,
     pid: 1,
     turn: 0,
     ships: [
       {id:1, name:Alpha-1, owner:1, class:6, warp:1, manu:1, power:1, pods:[{type:laser,status:ok},{type:laser,status:ok},{type:cabin,status:ok},{type:cabin,status:ok},{type:cabin,status:ok},{type:cabin,status:ok}], position: [1,2,3], velocity: [1,2,3]},
       {id:2, name:Beta-1,  owner:2, class:6, warp:1, manu:1, power:1, pods:[{type:laser,status:ok},{type:laser,status:ok},{type:cabin,status:ok},{type:cabin,status:ok},{type:cabin,status:ok},{type:cabin,status:ok}], position: [1,2,3], velocity: [1,2,3]}
     ],
     actions: []
}```

##### turn 1
*both players have accelerated and fired lasers at each other*
```
{result: ok,
  game: {_id: 1, creator: 1, status: ACTIVE, players:[1,2],
  turn: {
    _id: GUID,
    gid: 1,
    pid: 1, (no hidden movement, so 2 is same)
    turn: 1,
    ships: [ *** same as above because there were no actions *** ]
    actions: [
      {type: ACCELERATE, sid: 1, vector: [1,1,0], status: OK},
      {type: ACCELERATE, sid: 2, vector: [-1,0,0], status: OK},
      {type: FIRE0, sid: 1, targetSid: 2, toHitRoll: [1,6], damageRoll: [3,4], podRoll: [1,2], result: {type:DESTROY_POD, sid:2, pod:2}},
      {type: FIRE, sid: 1, targetSid: 2, distance: 3.2, action:SHOW_CHART_TOHIT, hilightColumn:2, hilightRow:1, prompt: "To Hit (2d6): 7 or less"},
      {type: FIRE_HIT, sid:1, targetSid: 2, dice:[1,6], result:HIT, action:SHOW_CHART_DAMAGE, hilightColumn:2, hilightRow:1, prompt: "Roll for damage location"},
      {type: FIRE_HITLOC, sid:1, targetSid: 2, dice:[3,4], result:POD, action:SHOW_CHART_POD, hilightColumn:1, prompt: "Roll for pod"},
      {type: FIRE_HITPOD, sid:1, targetSid: 2, dice:[1,2], result:POD2, action:DESTROY_POD},

      {type: FIRE, sid: 2, targetSid: 1, distance: 3.2, action:SHOW_CHART_TOHIT, hilight_column:2, hilight_row:1, prompt: "To Hit (2d6): 7 or less"},
      {type: FIRE_HIT, sid:2, targetSid: 1, dice:[4,6], result:MISS}
    ]
  }
}```

###### Features needed to implement above
* [ ] command getturn `getturn game1` (requires log in)
* [ ] command (n)ext - `n` (requires getturn)
* [ ] command (p)rev - `p` (requires getturn)
* [ ] command (exit) replay `exit` (requires getturn)
* [ ] command replay - `replay` (requires getturn)
* [ ] order accelerate - `order accelerate alpha-1 1 1 0` (requires getturn)
* [ ] order fire - `order fire alpha-1 beta-2` (requires getturn)
* [ ] order message - `message "hi there"` (requires getturn)
* [ ] command submit_orders `submit` (requires getturn)

# 2020-09-21

## boardgame.io
[bgio]
Trying to implement boardgame.io tutorial using "Plain JS" version without resorting to Parcel, which is abandoned, has huge overhead, requires serving websocket connections on random ports and doesn't work whatsoever.

Tutorial says it requires Parcel for object spread and module import support. I believe object spread is supported now in chrome, but what about module import?

[import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import) seems to have been supported in chrome since version 61 (2017-09-05)

[js]

### browser observations
[ref](https://stackoverflow.com/questions/55251956/how-does-javascript-import-find-the-module-without-an-extension)

* This is known issue.  ES2015 requires the .js extension.  boardgame.io doesn't  use it.
* boardgame.io uses 1500 node modules. why?
* [ ] how many of them are needed on the server and how many on the client?
* the ones on the client will have to be downloaded individually.  A thousand files need to be downloaded.
* Parcel deals with this by zipping them all up, transferring them over websockets and then unpacks them at the client. no shit.
* script src works fine.  App.js is fetched like this just fine.

Questions
* is the src=App2.js being run vs. loaded?   does ES6 import expect <script> tags in the js file?

* Error:  
Uncaught SyntaxError: Cannot use import statement outside a module on App.js:1:  
    
    import { Client } from 'boardgame.io/client';
    
* Error: Failed to load module script: The server responded with a non-JavaScript MIME type of "". Strict MIME type checking is enforced for module scripts per HTML spec.

* boardgame.io/client

  - This is a directory that contains only package.json:

    {
      "name": "boardgame.io/client",
      "private": true,
      "types": "../dist/types/packages/client.d.ts", 
      "main": "../dist/cjs/client.js",
      "module": "../dist/esm/client.js"
    }                                                                                                                                                                                                                                                                                            

main:
    * ../dist/cjs/client.js contains "require" statements that load node packages but don't work in the browser.  RequireJS is a packages that bolts on require support.

dist esm/client.js:

    import './Debug-a3a215ad.js';                              
    import 'redux';                                            
    import './turn-order-9d77ce4b.js';                         
    import 'immer';                                            
    import './reducer-87e23572.js';                            
    import 'flatted';                                          
    import './ai-dd52f27f.js';                                 
    import './initialize-5f4d5382.js';                         
    export { C as Client } from './client-5f602e0f.js';        
    export { L as LobbyClient } from './client-61b8ced8.js';   

> Import an entire module for side effects only, without importing anything. This runs the module's global code, but doesn't actually import any values.

    import '/modules/my-module.js';

[ES modules: A cartoon deep-dive](https://hacks.mozilla.org/2018/03/es-modules-a-cartoon-deep-dive/)
> ESM (EcmaScript modules) is a newer system which has been added to the JavaScript specification. Browsers already support ES modules, and Node is adding support.

At this point, it seems clear that the boardgame.io client implementation depends on many, many node modules (redux, immer, flatted, ai-dd52f27f, reducer), some of which are generated by npm.  The client is not clean, optimized javascript but a train wreak of potentially thousands of 3rd dependencies susceptible to abandonment and malware.

Verification of dependencies:

module | devDependencies | dependencies
-|-|-
 import 'redux';                   | 34 | 2
 x "loose-envify": "^1.4.0",       |  3 | 1
 xx "js-tokens"                   |  4 | 0
 x "symbol-observable": "^1.2.0"   |  7 | 0
 import 'immer';                   | 32 | 0
 import 'flatted';                 |  6 | 0
 import './Debug-a3a215ad.js';     
 import './turn-order-9d77ce4b.js';
 import './reducer-87e23572.js';   
 import './ai-dd52f27f.js';        
 import './initialize-5f4d5382.js';

It seems that there very few production dependencies (6)

Node support for ECM:
> Node.js 13.2.0 ships support for ECMAScript modules, known for their import and export statements. This support was previously behind the--experimental-module flag, which is no longer required; however the implementation remains experimental and subject to change.

I am running node 13.13.0

This worked (App.js):
    // import { Client } from 'boardgame.io/client';                            
    import { Client } from '../node_modules/boardgame.io/dist/esm/client.js';   

but now I get:

> index.html:1 Uncaught TypeError: Failed to resolve module specifier "redux". Relative references must start with either "/", "./", or "../".

## Everything about node is shit:
```
[jimu@osaka bgio-tutorial3]$ npx webpack main.js bundle.js                                               
One CLI for webpack must be installed. These are recommended choices, delivered as separate packages:    
 - webpack-cli (https://github.com/webpack/webpack-cli)                                                  
   The original webpack full-featured CLI.                                                               
We will use "npm" to install the CLI via "npm install -D".                                               
Do you want to install 'webpack-cli' (yes/no): yes                                                       
Installing 'webpack-cli' (running 'npm install -D webpack-cli')...                                       
+ webpack-cli@3.3.12                                                      
added 48 packages from 28 contributors and audited 542 packages in 4.087s 
```

ERROR in multi main.js ./bundle.js                                                         
Module not found: Error: Can't resolve 'main.js' in '/home/jimu/proj/bgio-tutorial3'       
 @ multi main.js ./bundle.js main[0]                                                       



    The 'mode' option has not been set, webpack will fallback to 'production' for this value. Set 'mode' option to 'development' or 'production' to 
enable defaults for each environment.
    You can also set it to 'none' to disable any default behavior. Learn more: https://webpack.js.org/configuration/mode/ 

 webpack.config.js

     npm i --development webpack webpack-cli

     module.exports = {
       optimization: {
         minimize: false
       }
    }; 


    cd dist
    ln -s ../node_modules/immer/dist/immer.module.js.map .
    npx webpack-cli --mode=development src/App.js

Problem:  

    🚨  Cannot read property 'type' of undefined                                                                      
    at Bundler.createBundleTree (/home/jimu/proj/bgio-tutorial/node_modules/parcel-bundler/src/Bundler.js:654:54) 
    at Bundler.createBundleTree (/home/jimu/proj/bgio-tutorial/node_modules/parcel-bundler/src/Bundler.js:721:12) 
    at Bundler.createBundleTree (/home/jimu/proj/bgio-tutorial/node_modules/parcel-bundler/src/Bundler.js:721:12) 
    at Bundler.bundle (/home/jimu/proj/bgio-tutorial/node_modules/parcel-bundler/src/Bundler.js:298:14)           
    at processTicksAndRejections (internal/process/task_queues.js:97:5) 

solution:
    https://parceljs.org/hmr.html#safe-write                                          

# 2020-09-27

* mixing svg and tables is a mistake.  The coordinates are all messed up.  I still cant find a reasonable way of converting svg coordinates to table cell coordinates.  This would be much easier if all rendering was done in canvas or svg.  This is javascript DOM hell.
