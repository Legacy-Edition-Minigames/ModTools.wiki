Every possible option in lebmod.json and what it can do


***

`name` Name of the mod, shown in the map voting menu and host options page

`description` Description for the mod, shown when opening the page to vote for the map

`authors` List of credits for the mod, shown in the map voting menu and host options

`version` Version of your mod, any string is accepted so any versioning system you want works

`id` The internal ID of your mod, please make sure this is unique, two maps with the same ID will cause issues
* *I suggest having a namespace for your mods, an example being `mynamespace.examplemod` as an id*

`type` The type of mod the mod is, currently this can only be set to `map`

`pack` The resource pack to use, default is `vanilla` check the the [Pack List](https://github.com/Legacy-Edition-Minigames/ModTools/wiki/List-of-built-in-resource-packs) for a full list of packs

[Battle map only] `hassmall` If the map has a Small variant or not in its files

[Battle map only] `haslarge` If the map has a Large variant or not in its files

[Battle map only] `haslargeplus` If the map has a Large+ variant or not in its files

[Battle map only] `hasremastered` If the map has a Remastered variant or not in its files

[Battle map only] `centercoords_small` The center of the map in the Small variant, coordinates are listed in the `X Y Z` format. This is only required if `hassmall` is set to `true`

[Battle map only] `centercoords_large` The center of the map in the Large variant, coordinates are listed in the `X Y Z` format. This is only required if `haslarge` is set to `true`

[Battle map only] `centercoords_largeplus` The center of the map in the Large+ variant, coordinates are listed in the `X Y Z` format. This is only required if `haslargeplus` is set to `true`

[Battle map only] `centercoords_remastered` The center of the map in the Remastered variant, coordinates are listed in the `X Y Z` format. This is only required if `hasremastered` is set to `true`
