**Before continuing, make sure that your map meets the [requirements to load properly](https://github.com/Legacy-Edition-Minigames/ModTools/wiki/Requirements-for-loading)**

Download the [Mod Template](https://github.com/Legacy-Edition-Minigames/Example-LEM-Mod) and extract the zip
* *Click on [`⤓ Code`](https://github.com/Legacy-Edition-Minigames/Example-LEM-Mod/archive/refs/heads/main.zip) at the top and download as zip.*

In Minecraft Save & Exit the world, and locate your world's folder
* *Before closing the world, go to the center of the map and use the F3 menu to get your coordinates, you'll need them later!*
* *You can find the world's folder by going to `Singleplayer` -> `Edit` -> `Open world folder`*

Copy your world's contents to `src/world/type`
* *Remove the contents of the Mod Template large world before copying*
* *Replace `type` with the map type world world was made for, if your map has only one type, use large*

***

in `src` there is a file named `lebmod.json`

Open `lebmod.json` with your favorite text editor
* *If you do not have a proper text editor installed, [Notepad++](https://notepad-plus-plus.org/) or [VSCode](https://code.visualstudio.com/) should work*

This file serves as your mod's settings file
* *This guide does not cover everything about this file, just the things required to get your mod working*
* *You can view full documentation of `lebmod.json` at [this page](https://github.com/Legacy-Edition-Minigames/ModTools/wiki/lebmod.json)*

Set your mod's name, description, and authors
* *Authors is listed as the mod's credits in-game, so make sure to list everyone who worked on the mod!*

Make sure that you copy the center coordinates of your map into the `centercoords_type` section
* *Replace `type` with the map type the coordinates are for*

***

Next, you'll want to move onto [compiling](https://github.com/Legacy-Edition-Minigames/ModTools/wiki/Compiling)