Welcome to the mameXML2SQLite3 wiki!

So, ok!, you have a romset of MAME games and only want a few games. Or maybe you have a new Mame version, but you need to know which games continues working on your MAME. This script is for you.  
You can learn more about MAME world here: [https://mameworld.info/](https://mameworld.info/)  

You can also take advantage of a few features:  

# Features:
### SQLite3 database.
MAME can generate a very laaaarge xml file with information about the games that composes the Romset. By running this script you can navigate the information in a simple SQLite3 database. **Notice** that not all information at the xml is collected.  

### Create a bios folder with all bios roms
This allows you to extract a copy of all the bios form the Romset.  

### Search and copy a rom from Romset to custom Roms Folder
Starts an interface to find a rom by name and copy the needed files from the Romset to your custom folder of roms. Needed files are: game-roms, bios, chds, parent's if it is a clone, some devices not included in the roms-zip files, and also samples, snap, video-snaps and cheats file if any. It also renames some roms inside the .zip file and checks its SHA1.    

### Search and remove a ROM from the custom Roms Folder
Just delete the rom-zip file from your **custom roms** folder, and CHDs, snap,video-snap, cheat, samples.  

### Check a game-romset for file integrity
This allows you to check a game on your Romset. Finds and checks their SHA1 hash inside the zip file, and it also checks if all the needed files are at the Romset for this game to work.  

### Add bestgames.ini information to database
This is a file with the personal ranking by Progetto. You can find this file here:  
[https://www.progettosnaps.net/bestgames/](https://www.progettosnaps.net/bestgames/).  
Adding this information to the database allows you filter and manage a new column at your CSV file called 'score'. Obviously, you can modify and setup your personal rankings.  

### Add catver.ini information to database
This is a file with the categories of the games, You can find this file here:  
[https://www.progettosnaps.net/catver/](https://www.progettosnaps.net/catver/).  
Adding this information to the database allows you filter and manage a new column at your SQL/CSV file called 'catver'. Now you can filter by category.  

### Generate a games-list in CSV format (gamelist.csv)  
Just export a game list in CSV. You can open it with a spreadsheet, add information, filter, add new columns, and work with it. You can also put some commands on the action column. It is a very simple **TAB tabulated CSV** file.  
More information on CSV Wiki page.  

### Process actions in games-list CSV file (gamelist.csv)
This file has an action column where you can add several actions to do with this games. Actions are: "add", "remove" and "check", always related to the game. At the end you will find a modified CSV with the results.  
You can also use "add snap", "add cheat", "add vsnap" and "add cheats" to copy just this kind of stuff.  
You can also add new columns to add your custom data and maintain your gamelist.  

If you use the SCV game-list, is a good idea to "check" before "add" this games to your custom rom folder.

### Mark games at your custom roms folder in gamelist.csv
Well, you have already a lot of roms in your cabinet. This is your custom romset. This action marks all this roms at the CSV file.  
 
### Move all bios files from Custom Romset to Bios folder  
This options is intended to clean the custom-rom folder of bios files. Some old frontend shows every rom-zip file as a game when a mainlist is generated. This solves this problem. On the other hand, some MAME versions, needs to store bios files besides the roms. Whith this option, you can move bios out from your custom romset, generate de maingame list on your frontend, and move back again this bios among the rom-zip files.   

More information on wiki pages: [https://github.com/pablo33/mameXML2SQLite3/wiki/Launching-and-working-with-the-script](https://github.com/pablo33/mameXML2SQLite3/wiki/Launching-and-working-with-the-script)