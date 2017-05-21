### Design specifications

The purpose of creating this app was to learn object oriented Java and how to use databases with it. Users are able to add players to the game, and after the game the winner will be added to the database. If the user has already won a game before his/her number of wins will be updated. Users can also clear the database.![UML](http://i.imgur.com/pjKMLNj.png)



 ### Database implementation

![Data model](http://i.imgur.com/SPALPep.png)

Currently the database consists of only one table to keep track of winners. Future versions will keep track of the number of games players have played, number of throws and number of throws missed. The app uses SQlite to make it portable and not require MySQL database. This means that phpMyAdmin cannot be used, test data can be inserted when viewing list of winners. The database will be created when the app is first run.

### Overview of the GUI
![GUI 1](http://i.imgur.com/J2AAiJz.png)

When the user first opens the app they can choose to start a new game, view the list of winners or view the rules. 

![GUI 2](http://i.imgur.com/pTsjHsi.png)
![GUI 3](http://i.imgur.com/Pd0WJ7f.png)

Add player button allows players to add players to the game, start game starts the game provided there are at least two players. 

### Installation

Download the .zip file and unzip it, double click Mölkky.jar to run the app. MySQL server is not needed. 





