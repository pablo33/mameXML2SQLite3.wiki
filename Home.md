Welcome to the mameXML2SQLite3 wiki!

Yes, you have a romset of MAME games and only want a few games. This script is for you.
You can learn more about MAME world here: [https://mameworld.info/](https://mameworld.info/)  

You can also take advantage of a few features:  

# Features:
### SQLite3 database.
MAME can generate a very laaaarge xml file with information about the games that composes the romset. By running this script you can navigate the information in a simple SQLite3 database. **Notice** that not all information at the xml is collected.

The database has the same name as the .xml file.

### Create a bios folder with all bios roms
This allows you to get a copy of all the romset bios.

### Search and copy a rom from Romset to custom Roms Folder
Starts an interface to find a rom by name and copy the needed files from the Romset to your custom folder of roms. Needed files are: game-roms, bios, chds, parent's if it is a clone, and also samples, snap and cheat file if any.

### Search and remove a ROM from the custom Roms Folder
Just delete the main game-rom from your custom roms folder. Other files, remains.

### Generate a games-list in CSV format (gamelist.csv)
Just export a game list in CSV. You can open it with a spreadsheet, add information, filter, add new columns, and work with it. You can also put some commands on the action column. It is a very simple TAB tabulated CSV file.
More information on CSV Wiki page.

### Process actions in games-list CSV file (gamelist.csv)
This file has an action column where you can add several actions to do with this games. Actions are: "add", "remove" and "check", always related to the game.

At the end you will find a new CSV with the results.

### Add bestgames.ini information to database
This is a file with the personal ranking by Progetto. You can find this file here: [https://www.progettosnaps.net/bestgames/](https://www.progettosnaps.net/bestgames/).
Adding this information to the database allows you filter and manage a new column at your CSV file called 'score'. Obviously, you can modify and setup your personal rankings.

### Check a game romset for file integrity
This allows you to check a game. Finds and checks their SHA1 hash inside the zip file, and it also checks if all the needed files are at the Romset for this game to work.

If you use the SCV game-list, is a good idea to "check" before "add" this games to your custom rom folder.

More information on wiki pages: [https://github.com/pablo33/mameXML2SQLite3/wiki/Launching-and-working-with-the-script](https://github.com/pablo33/mameXML2SQLite3/wiki/Launching-and-working-with-the-script)