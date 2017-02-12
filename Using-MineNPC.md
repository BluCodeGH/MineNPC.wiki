Now that you've installed MineNPC, you should try it out! The first step is to generate a setup one-command install. This needs to be done once for every world you use MineNPC in.

To generate the setup install, simply go to where you extracted MineNPC to and double-click `MineNPC.exe`. When it prompts you, input `\setup` and press ENTER. It will automatically copy the command to your clipboard, so you just need to go into a world and press CTRL+V in a command block and power it.

Now it's time to make an NPC!

1. Download the `basicExample` npc file [here](https://github.com/BluCodeGH/MineNPC/tree/master/examples)

2. Put it in the same folder as where you extracted MineNPC, or put it in a location you know the path to.

3. If your on Windows, run `MineNPC.exe` by double clicking. If your on linux, open a terminal and `cd` to where you extracted MineNPC, and then run `./MineNPC`. When it asks, input the name of the file if you put it in the same folder, in this case `basicExample.npc`, or the path to where you put it.

4. As with the setup install, it will automatically copy the command to your clipboard, and you need to paste in into a command block. If everything works, it will create your NPC.

5. To move your NPC to where you want it, simply go to where it should be and type `/tp @e[name=INSERTNAME,tag=talks] @p`, replacing `INSETNAME` with the name of the NPC, in this case `basicExample`

**Note:** There must be three blocks of empty space above where you place the installation command block the first time, and also above the first, purple command block for each NPC install.

You're finished! To start the NPC talking simply right-click it. Now you should open `basicExample.txt` in a text editor to get a sense of whats going on.

Now head to [Creating your own NPC](https://github.com/BluCodeGH/MineNPC/wiki/Creating-your-own-NPC) to make your own!