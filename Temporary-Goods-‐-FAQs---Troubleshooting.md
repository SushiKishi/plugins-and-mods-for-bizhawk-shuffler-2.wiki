## It's saying I have a duplicate file

If you only see this message once, even one per individual game, you can *probably* ignore this. It means the Plugin found one of your Temporary Goods games both in the active game folder -and- in storage, when you only need one copy.  It's just letting you know that it's renaming one of the duplicates, so that it can keep both of your files while also keeping them both in storage, just in case there is something different between the two files and you did need them both.


## Something Something Multi-Disc, Multi-File games.

Go [here](https://github.com/SushiKishi/plugins-and-mods-for-bizhawk-shuffler-2/wiki/Temporary-Goods-%E2%80%90-Disc%E2%80%90Based,-MAME,-and-Multi%E2%80%90Disc-games).


## It ain't workin'

Enable the verbose/debugging mode and watch the Lua console; it will give you some insight as to what's doing (or trying to do) in the background.  If that doesn't help you solve the problem, [post an issue](https://github.com/SushiKishi/plugins-and-mods-for-bizhawk-shuffler-2/issues).


## How do I put "temporary game" in the active list from the very start of the shuffler?"

There's two days to do this.

A) Set up as normal, and make trigger files for each game you want in the active list.  On the first game swap (usually the initial one starting the Shuffler), it will add them to your game list.

B) Rename your "Temporary" games, then add them to the `games` folder before starting.  The plugin works by naming your Temporary Goods with the `_TempGoods_` prefix while they're active. For example, if you want `Donkey Kong.nes` to be a Temporary Good game, and you want it active at the start, rename it to `_TempGoods_Donkey Kong.nes` and add it to the `games` folder. The plugin will fix the file name on its own when needed.


## Why is it called Temporary Goods?

It's an [unused item](https://tcrf.net/EarthBound#Temporary_Goods) in the game EarthBound, which is my favorite game of all time.