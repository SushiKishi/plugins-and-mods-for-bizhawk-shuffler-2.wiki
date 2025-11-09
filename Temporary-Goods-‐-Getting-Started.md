## Installation

Simply extract the zip folder into your Bizhawk Shuffler 2's `plugins` directory! The file `temporary-goods.lua` and the folder `TempGoods` should be in the same folder as the other plugins (e.g. `color-highlight.lua`, `countdown.lua`)


## Trigger Files

This is probably what you're here for -- how do you trigger the plugin to add your Temporary Goods into the game list?

In the Plugin's `TempGoods` folder, there is a `Restore` folder. This is where you're put all of your trigger files to add games to the game list.

On every game swap, the pluging will look in the `Restore` folder for any files with **the same filename** as your Temporary Goods, or **the same filename with .txt at the end**. For example, if your list of Temporary Goods games is as follows:

* `Donkey Kong.nes`
* `Final Fantasy IV.sfc`
* `EarthBound.smc`

And you want to activate Donkey Kong, then you'll create a file named `Donkey Kong.nes` or `Donkey Kong.nes.txt` and place it in the `Restore` folder.

How you do this is up to you, but is really outside the scope of this walkthrough. Stream Decks can do this with a [plugin](https://github.com/BarRaider/streamdeck-textfiletools?tab=readme-ov-file). If you need more guidance beyond this, you'll unfortunately have to look elsewhere:

* I imagine any stream bots that runs locally can do this. [Firebot](https://firebot.app/) and [Mix It Up](https://mixitupapp.com/) are good places to start with helpful Discord communities to get you started.
* SAMMI can also do this, but it much less user friendly. I imagine if you know how to use SAMMI you're not reading this part of the walkthrough.
* I do not think any cloud-based bots can do this, as it requires making a file on your local computer without any human interaction.

## How to use -- Step By Step

**1) Put all of your "Temporary Goods" games into the Storage folder**

The TempGoods folder that comes with the plugin has two folders. `Storage` is just that -- where you store the games you want to play temporarily, and where the plugin will return them to when you're done playing with them.

**2) Enable the plugin**

When you launch the shuffler, the initial setup screen will have a "Setup Plugins" button. Click this, then choose Temporary Goods from the drop down menu and click "Select."

Now you can click on "Enable." There is only one option at this time -- whether or not you want "debugging" messages to appear in the console. Generally, you do not need this enabled.  If you're having a hard time getting something to work, and want to try to figure out why, you can enable this.

**3) Start playing!**

Just, uh, start playing!

**4) Trigger the plugin** as needed.

See the section above if you need more help.

**5) Finish your Temporary Game!**

When you're done with the incentive, simply mark the game as complete the way you do any other game in the Bizhawk Shuffler.

**6) Repeat steps 4 and 5 as needed.**

If you need to add a "completed" Temporary Good to the game list for a second (or more) playthrough, simply trigger the plugin again like you did in step 4.


## But I want my Temporary Good game to be active at the start of the Shuffler!

Either A) set everything up as above, but create the trigger files before you start playing, or B) add your Temporary Good game TO the Shuffler's `games` folder, but **rename the game**.

The plugin keeps track of games by using the `_TempGoods_` prefix, so if you want, say, `Donkey Kong.nes` to be a Temporary Goods game, but you want it in the game list at the start, put it in your `games` folder with the name `_TempGoods_Donkey Kong.nes`.

## Disc-based, Multi-Disc, or Arcade games

Read [here](https://github.com/SushiKishi/plugins-and-mods-for-bizhawk-shuffler-2/wiki/Temporary-Goods-%E2%80%90-Disc%E2%80%90Based,-MAME,-and-Multi%E2%80%90Disc-games).