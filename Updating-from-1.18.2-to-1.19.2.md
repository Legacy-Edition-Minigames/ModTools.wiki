This guide will show you how to update your mod to 1.19.2 from 1.18.2

In your mod's repository, open the file `src/world/dimension_type.json`

Inside this file, you will need to make some changes to add compatibility, you can see the changes required [here.](https://github.com/Legacy-Edition-Minigames/Example-LEM-Mod/commit/81bb11bcb26c87ee1d77a723a5766ff53c080c45)

If that still doesnt work, you can use [Misode's dimension type generator](https://misode.github.io/dimension-type/) and change it from `1.18.2` to `1.19` at the top right

From here, recompile your mod and you should be good!

**Note: You can still build your world in 1.18.2! You just need to update the `dimension_type.json` file**
