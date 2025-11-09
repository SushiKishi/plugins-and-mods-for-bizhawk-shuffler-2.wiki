## TLDR:

A) The file you put into `storage` is the file you use with the `File >> Open` dialog box.  E.G., `Playstation1Game.cue` or `Bundled MAME Game.xml`. Everything else (e.g. `Playstation1Game.bin` or `Mame Game.chd`) goes into the Shuffler's `games` directory.
B) Unless you're using XML files then just put the XML file into `storage` and don't move the other files after you make your XML file!
C) If you make an XML file, **YOU HAVE TO SAVE IT IN THE SHUFFLER'S `GAMES` FOLDER!** You can move it into Storage after you save it, but you have to initially save it in the Games folder in order for the file to find your, well, other files.

If you need more help, read on.

## Disc-based games

You absolutely can follow the guidance from the original Bizhawk Shuffler 2 FAQ, which is simply to put all of your files in the `games` directory. *However,* that advice is assuming you aren't trying play hot potato with the game in question, and if you're using this plugin you're trying to play hot potato.

What's important here is to know which file you'd use if you were just trying to open the game with the `File >> Open Rom` dialog box. In most cases, this is the `.cue` file for PSX games.  Stick all your `.bin` files in the Shuffler's `games` directory, but stick all your `.cue` files in the TempGoods' Storage directory, and you should be good to go.

You can also bundle the files and make an .XML; follow the [Bizhawk Shuffler's official guide](https://github.com/authorblues/bizhawk-shuffler-2/wiki/Multi-disc-games) for multi-disc games, **and remember to save the .XML file in the Shuffler's `games` directory!`** You can move it into Storage after you save it, but you have to initially save it in the Games folder in order for the file to find your, well, other files.


## MAME / Arcade games with a .CHD

You can follow the simple walkthrough [here](https://tasvideos.org/Bizhawk/MAME#MultiPackageGames) or the Area 51 or Guilty Gear XX examples [here](https://tasvideos.org/Bizhawk/MAME/VideoTutorial#Area51). Just remember that **when you save the .XML file, you need to save it in the Shuffler's `games` directory`**. You can move it into Storage after you save it. You can move it into Storage after you save it, but you have to initially save it in the Games folder in order for the file to find your, well, other files.


## Multi-Disc Games

Follow the Bizhawk Shuffler's [walkthrough](https://github.com/authorblues/bizhawk-shuffler-2/wiki/Multi-disc-games) for Multi-Disc games. **And remember to save the .XML file in the Shuffler's `games` directory**! You can move it into Storage after you save it, but you have to initially save it in the Games folder in order for the file to find your, well, other files.