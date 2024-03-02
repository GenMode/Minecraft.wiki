# About
*Welcome to the Data API wiki*
|Dev Resources|
|:-:|
|[![](https://i.imgur.com/72Cmru1.png "Title card for Data API")](https://i.imgur.com/SJ2MbW1) <br></br> <br>**Edition:** [Java Edition](https://minecraft.fandom.com/wiki/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Type:** [Datapack](https://minecraft.fandom.com/wiki/Data_pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Release Date:** `June 6, 2023`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Latest Update:** [v0.2](https://modrinth.com/datapack/developer-resources/version/0.2)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Versions:**</br> <br>[1.16](https://minecraft.fandom.com/wiki/Java_Edition_1.16) - [1.20](https://minecraft.fandom.com/wiki/Java_Edition_1.20)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Dependencies:**</br> <br>`None`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Downloads:**</br> <br>• [Modrinth](https://modrinth.com/datapack/developer-resources)</br> <br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-developer-resources/)</br>|

This datapack was made when I realized a lot of my API's features should be more accessible to the public. [Minecraft](https://minecraft.fandom.com/wiki/Minecraft) severely lacks tools for developers and with this I hope that issue will be at the very least lessened.

<br></br>
<br></br>
# Features
### Custom Development Support
<details>
<summary> Custom Durability </summary>

Uses nbt tags to change the durability of armor/tools. Set the dbt tag and it does the rest for you

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17 to 1.20.2 | v0.2 only | {data:{Durability:{`Dbt`:`#`}}} | Sets the custom durability of an item |
| 1.20.2+ | v1.3.0+ | {data:{CustomDurabilityData:{`dbt`:`#`}}} | Sets the custom durability of an item |
| 1.17 to 1.20.2 | v0.2 only | {data:{Durability:{`BaseDbt`:`#`}}} | Sets the vanilla durability of an item (OPTIONAL) |
| 1.20.2+ | v1.3.0+ | {data:{CustomDurabilityData:{`base_dbt`:`#`}}} | Sets the vanilla durability of an item (OPTIONAL) |
</details>

<details>
<summary> Custom Enchantments </summary>
This fixes enchantments from clearing after an item is modified by readding them to the `Enchantments:[...]` item tag. This does not decide an enchantment's functionality other than that

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.0+ | {data:{Enchantments:[{`id`:`"..."`}]}} | Sets the id data of a dummy enchantment |
| 1.17+ | v0.0+ | {data:{Enchantments:[{`lvl`:`...`}]}} | Sets the level data of a dummy enchantment |
| 1.17+ | v0.0+ | {data:{Enchantments:[{Name:'{"...":"..."}'}]}} | Sets the display name of a dummy enchantment |  
</details>

<details>
<summary> Custom GUIs </summary><blockquote>

These cutom GUIs are very modular and they only require you to have one [Barrel](https://minecraft.fandom.com/wiki/Barrel) and one [Marker](https://minecraft.fandom.com/wiki/Marker) in the same location. 
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1664710065658511362 "Datapack Gen (Twitter)")

<details>
<summary> Scores: (run as Marker) </summary>

| MC Version | DP Update | Objective | Value | Description |
| :-: | :-: | :-: | :-: | :- |
| 1.17+ | v0.2+ | dev.GUI | -1 | Manually initializes a GUI page, making the items present in the barrel unremovable by the player |
| 1.17+ | v0.2+ | dev.GUI | 0 | Sets the GUI to an "Editing..." page allowing for the creation of more pages |
| 1.17+ | v0.2 only | dev.GUI | 1..9 | Sets the GUI to a page with a corresponding id |
| 1.20.2+ | v1.3.0+ | data.GUI | 1.. | Sets the GUI to a page with a corresponding id |
| 1.17+ | v0.2 only | dev.GUIbutton | 0..26 | Is activated when a player interacts with a `GUI:"button"` item. The score corresponds to which slot the `button` was located in |
| 1.20.2+ | v0.3.0+ | data.GUIbutton | 0..26 | Is activated when a player interacts with a `GUI:"button"` item. The score corresponds to which slot the `button` was located in |
</details>

<details>
<summary> Tags: (run as Marker) </summary>

| MC Version | DP Update | Item NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17 to 1.20.2 | v0.2 only | data:{GUI:[{`page`:<`1 to 9`>}]} | **REQUIRED!!!!!** Specifies the id for a GUI page |
| 1.20.2+ | v1.3.0+ | data:{GUI:[{`page`:`#`}]} | **REQUIRED!!!!!** Specifies the id for a GUI page |
| 1.17+ | v0.2 only | data:{GUI:[{page:#, `ItemCount`:`#`}]} | **REQUIRED!!!!!** Must match the number of GUI items |
| 1.20.2+ | v1.3.0+ | data:{GUI:[{page:#, `item_count`:`#`}]} | **REQUIRED!!!!!** Must match the number of GUI items |
| 1.17+ | v0.2+ | data:{GUI:[{page:#, Items:[{Slot:#, Item:{tag:{data:{`GUI:1b`}}}}]}]} | Sets an item in a storage to a GUI item |
| 1.17+ | v0.2+ | data:{GUI:[{page:#, Items:[{Slot:#, Item:{tag:{data:{`GUI:"button"`}}}}]}]} | Sets an item in a storage to a GUI button. When interacted with it will run a scoreboard update |
| 1.17 to 1.20.2 | v0.2 only | data:{GUI:[{page:#, `ConvertData:1b`}]} | Sets a page to add temporary NBT tags under `{data:{OreDict:[...]}}` to aid in detection |
| 1.20.2+ | v1.3.0+ | data:{GUI:[{page:#, `convert_data:1b`}]} | Sets a page to add temporary NBT tags under `{data:{OreDict:[...]}}` to aid in detection |
| 1.17 to 1.20.2 | v0.2 only | data:{GUI:[{page:#, `DefaultHome:1b`}]} | Specified page is returned to when barrel is closed |
| 1.20.2+ | v1.3.0+ | data:{GUI:[{page:#, `default_home:1b`}]} | Specified page is returned to when barrel is closed |
| 1.17 to 1.20.2 | v0.2 only | data:{GUI:[{page:#, `KeepItems:1b`}]} | Items are no longer returned to a player's inventory when  swapping to the specified page unless the location of an item conflicts with the other page's GUI |
| 1.20.2+ | v1.3.0+ | data:{GUI:[{page:#, `keep_items:1b`}]} | Items are no longer returned to a player's inventory when swapping to the specified page unless the location of an item conflicts with the other page's GUI |
| 1.17 to 1.20.2 | v0.2 only | data:{GUI:[{page:#, `RetrunItems:1b`}]} | Items are returned to a player's inventory when barrel is closed |
| 1.20.2+ | v1.3.0+ | data:{GUI:[{page:#, `return_items:1b`}]} | Items are returned to a player's inventory when barrel is closed |
| 1.17 to 1.20.2 | v0.2 only | data:{GUI:[{page:#, `StoreItems:1b`}]} | Items placed in the barrel's inventory will be stored in the GUI page when swapping to other pages |
| 1.20.2+ | v1.3.0+ | data:{GUI:[{page:#, `store_items:1b`}]} | Items placed in the barrel's inventory will be stored in the GUI page when swapping to other pages |
</details>

<details>
<summary> Functions: (run as Marker) </summary>

| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.17 to 1.20.2 | v0.2 only | `/function dev:run/blocks/containers/gui/drop_items` | Clears all GUIs and drops all non-GUI items stored in the marker |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/remove` | Clears all GUIs and drops all non-GUI items stored in the marker |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/switch_pages` {`pageA`:`#`, `pageB`:`#`} | Switches the id of both pages (also works with empty page slots) |
| 1.17 to 1.20.2 | v0.2 only | `/function dev:run/blocks/containers/gui/pages/remove/page_#` | Removes specified GUI page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/remove_page` {`page`:`#`} | Removes specified GUI page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/set_button` {`page`:`#`, `slot`:`#`} | Sets a specific `slot` in a specific page as a GUI `button` |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/remove_button` {`page`:`#`, `slot`:`#`} | Removes a `button` from a specific `slot` on a specific page |
| 1.17 to 1.20.2 | v0.2 only | `/function dev:run/blocks/containers/gui/pages/set_to_convert_nbt/page_#` | Sets the nbt tag `ConvertData:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/set_to_convert_data` {`page`:`#`} | Sets the nbt tag `convert_data:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/remove_convert_data` {`page`:`#`} | Removes the nbt tag `convert_data:1b` from specified page |
| 1.17 to 1.20.2 | v0.2 only | `/function dev:run/blocks/containers/gui/pages/set_as_home/page_#` | Sets the nbt tag `DefaultHome:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/set_as_default_home` {`page`:`#`} | Sets the nbt tag `default_home:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/remove_default_home` | Removes the nbt tag `default_home:1b` from all pages |
| 1.17 to 1.20.2 | v0.2 only | `/function dev:run/blocks/containers/gui/pages/set_to_keep_items/page_#` | Sets the nbt tag `KeepItems:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/set_to_keep_items` {`page`:`#`} | Sets the nbt tag `keep_items:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/remove_keep_items` {`page`:`#`}  | Removes the nbt tag `keep_items:1b` from specified page |
| 1.17 to 1.20.2 | v0.2 only | `/function dev:run/blocks/containers/gui/pages/set_to_return_items/page_#` | Sets the nbt tag `ReturnItems:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/set_to_return_items` {`page`:`#`} | Sets the nbt tag `return_items:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/remove_return_items` {`page`:`#`}  | Removes the nbt tag `return_items:1b` from specified page |
| 1.17 to 1.20.2 | v0.2 only | `/function dev:run/blocks/containers/gui/pages/set_as_storage/page_#` | Sets the nbt tag `ReturnItems:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/set_as_storage` {`page`:`#`} | Sets the nbt tag `return_items:1b` on specified page |
| 1.20.2+ | v1.3.0+ | `/function data:run/blocks/containers/gui/pages/remove_storage` {`page`:`#`}  | Removes the nbt tag `return_items:1b` from specified page |
</details>
</details>

<details>
<summary> Custom Hats </summary>
Swaps out between two items and their custom model data to simulate a hat function. Works on entities as well.

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| 1.17+ | v0.2+ | {data:{CustomHatData:{`hat_off`:`{...}`}}} | Sets the data for the item when not on a player/entity's head |
| 1.17+ | v0.2+ | {data:{CustomHatData:{`hat_on`:`{...}`}}} | Sets the data for the item when on a player/entity's head |
| 1.17+ | v0.2+ | {data:{CustomHatData:{hat_`<on\|off>`:{`id`:`"..."`}}}} | Sets the item's ID depending on its slot location |
| 1.17+ | v0.2+ | {data:{CustomHatData:{hat_`<on\|off>`:{`CustomModelData`:`#`}}}} | Sets the item's model data depending on its slot location |
</details>

<details>
<summary> Custom Mobs </summary>

To make a custom [mob](https://minecraft.fandom.com/wiki/Mob) you need a base mob and an entity that displays the model
- In `v1.3.0+` you just need an [Item Display](https://minecraft.fandom.com/wiki/Display) that has the tag `data.MOBMODEL` riding the base mob.
- In `v0.1 to v0.2` you need the base mob and an [Armor Stand](https://minecraft.fandom.com/wiki/Armor_Stand) with both having the same score on the [objectives](https://minecraft.fandom.com/wiki/Scoreboard#Objectives) `dev.MobUUID` & `dev.MobUUID2` respectively
- If you name a mob with a [Name Tag](https://minecraft.fandom.com/wiki/Name_Tag) the name will be displayed on the model as well

The following are tags you can give to an item in an armor stand's head or item display (depending on the update) to set what models get swapped to
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"fallback"`, `item:{...}` }]}}} | Swaps to data if all other conditions fail |
| 1.16 to 1.20.2 | v0.1 to v0.2 | {data:{CustomEntityData:{standing:{`id:"..."`, `CustomModelData:...`} }}} | Swaps to model when base mob is standing |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"standing"`, `item:{...}`}]}}} | Swaps to model when base mob is standing |
| 1.16 to 1.20.2 | v0.1 to v0.2 | {data:{CustomEntityData:{sitting:{`id:"..."`, `CustomModelData:...`} }}} | Swaps to model when base mob is sitting |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"sitting"`, `item:{...}`}]}}} | Swaps to model when base mob is sitting |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"suffocating"`, `item:{...}` }]}}} | Swaps to model when base mob is outside of water |
| 1.16 to 1.20.2 | v0.1 to v0.2 | {data:{CustomEntityData:{walking:{`id:"..."`, `CustomModelData:...`} }}} | Swaps to model when base mob is moving |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"moving"`, `item:{...}`}]}}} | Swaps to model when base mob is moving |
| 1.16 to 1.20.2 | v0.1 to v0.2 | {data:{CustomEntityData:{hurt:{`id:"..."`, `CustomModelData:...`}}}} | Swaps to model when base mob is hurt |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[`model:"hurt"`, `item:{...}` }]}}} | Swaps to model when base mob is hurt |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"sitting_hurt"`, `item:{...}`}]}}} | Swap to model when base mob is hurt while sitting 
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"suffocating_hurt"`}]}}} | Swap to model when base mob is hurt while outside of water |
| 1.16 to 1.20.2 | v0.1 to v0.2 | {data:{CustomEntityData:{death:[{`Frame:1b to 4b`, `id:"..."`, `CustomModelData:...`}]}}} | Swaps into 4 frames of models when base mob dies |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"dead"`, `frames:[{item:{...}}, ...]`]}}} | Swaps into frames when base mob dies |
| 1.20.2+ | v1.3.0 | {data:{CustomEntityData:{animations:[{`model:"suffocating_dead"`, `frames:[{item:{...}}, ...]`]}}} | Swaps into frames when base mob dies while outside water |
</details>

<details>
<summary> Custom NBT Smelting </summary>

Merges nbt to an item's smelting output. `(Note: items won't continue smelting unless they have a valid output)`
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1751795617951879597)

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| N/A | Demo Vid | {data:{smelt_data:{`item`:`{...}`}}} | Merges item data to output when smelted  |
| 1.20.2+ | v0.3.0+ | {data:{CustomSmeltData:{`item`:`{...}`}}} | Merges item data to output when smelted |
| 1.20.2+ | v0.3.0+ | {data:{CustomSmeltData:{`entity:"..."`, `nbt:"..."`}}} | Merges output data with entity path when smelted |
| 1.20.2+ | v0.3.0+ | {data:{CustomSmeltData:{`loot`:`"..."`}}} | Merges item data from loot table to output when smelted |
| 1.20.2+ | v0.3.0+ | {data:{CustomSmeltData:{`loot_table`:`"..."`}}} | Merges item data from loot table to output when smelted |
| 1.20.2+ | v0.3.0+ | {data:{CustomSmeltData:{`storage:"..."`, `nbt:"..."`}}} | Merges output data with storage path when smelted |
</details>

<br></br>
### Blocks

<details>
<summary> [Expand] </summary>

**Block Entities** `1.17+`

Minecraft [blocks](https://minecraft.fandom.com/wiki/Block) can't be targeted in a range or have their location selected. Now when placing down some blocks a Marker will also be placed on its location as well. The Marker can be selected by its nbt data: `@e[type=minecraft:marker, nbt={data:{BlockID:"..."}}]

| DP Update | Block |
| :-: | :-: |
| v0.2+ | [#Campfires](https://minecraft.fandom.com/wiki/Campfire) |
| v0.2+ | [Cauldrons](https://minecraft.fandom.com/wiki/Cauldron)  |
| v0.2+ | [Crafting Table](https://minecraft.fandom.com/wiki/Crafting_Table) |
| v0.2+ | [Fletching Table](https://minecraft.fandom.com/wiki/Fletching_Table) |
| v0.2+ | [#Furnaces](https://minecraft.fandom.com/wiki/Furnace) |
| v0.2+ | [Smithing Table](https://minecraft.fandom.com/wiki/Smithing_Table) |
</details>

<br></br>
### Functions

<details>
<summary> [Expand] </summary>

**Array:**
|MC Version | DP Update | Command | Macro Arguments | Description|
| :-: | :-: | :- | :-: | :- |
| 1.16+ | v0.2+ | function dev:run/commands/array/cycle | - | Cycles data in an array and output it to storage dev:temp NBT.Output (requires data in storage dev:temp NBT.Array) |
| 1.16+ | v0.2+ | function dev:run/commands/array/remove | - | Removes targeted value and output it to storage dev:temp NBT.Output (requires data in storage dev:temp under NBT.Array & NBT.Target) |

**Calculate:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.20.2 | v1.3.0 | function data:run/commands/calculate | {args:{`input`:`#`}} <br>{args:{input:{`block:"..."`, `nbt:"..."`}}}</br> <br>{args:{input:{`entity:"..."`, `nbt:"..."`}}}</br> <br>{args:{input:{score:{`name:"..."`, `objective:"..."`}}}}</br> <br>{args:{input:{`storage:"..."`, `nbt:"..."`}}}</br> <br>{args:{input:{`min:#`, `max:#`}}}</br> | sets the calculator's input (defaults to 0) |
| 1.20.2 | v1.3.0 | function data:run/commands/calculate | {args:{`input2`:`#`}} <br>{args:{input2:{`block:"..."`, `nbt:"..."`}}}</br> <br>{args:{input2:{`entity:"..."`, `nbt:"..."`}}}</br> <br>{args:{input2:{score:{`name:"..."`, `objective:"..."`}}}}</br> <br>{args:{input2:{`storage:"..."`, `nbt:"..."`}}}</br> <br>{args:{input2:{`min:#`, `max:#`}}}</br>  | sets the calculator's second input (defaults to 0) |
| 1.20.2 | v1.3.0 | function data:run/commands/calculate | {args:{`operation`:`"add\|subtract\|multiply\|divide\|square\|sqrt"`}} <br>{args:{operation:{`block:"..."`, `nbt:"..."`}}}</br> <br>{args:{operation:{`entity:"..."`, `nbt:"..."`}}}</br> <br>{args:{operation:{score:{`name:"..."`, `objective:"..."`}}}}</br> <br>{args:{operation:{`storage:"..."`, `nbt:"..."`}}}</br> <br>{args:{operation:{`min:#`, `max:#`}}}</br> | sets the calculator's operation (defaults to "add") |
| 1.20.2 | v1.3.0 | function data:run/commands/calculate | {args:{`output`:`feedback`}} <br>{args:{output:{`block:"..."`, `nbt:"..."`}}}</br> <br>{args:{output:{`entity:"..."`, `nbt:"..."`}}}</br> <br>{args:{output:{score:{`name:"..."`, `objective:"..."`}}}}</br> <br>{args:{output:{`storage:"..."`, `nbt:"..."`}}}</br> | sets the calculator's output (defaults to "feedback"). Adding "feedback:1b" anywhere within `output:{...}` will run a feedback text as well |

**Disable Hoppers:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.16+ | v0.0+ | function dev:run/commands/disable_connected_hoppers | - | Disables [hoppers](https://minecraft.fandom.com/wiki/Hopper) connected to selected location |
    
**Drop Item:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.17+ | v0.2 only | function dev:run/commands/drop_item/`armor`\|`container`\|`weapon`.`...` | - | Set an item to drop at a specified slot in a player (or entity)'s inventory |
| 1.20.2+ | v1.3.0+ | function data:run/commands/drop_item | {name:"`armor`\|`container`\|`weapon`.`...`", nbt:"`...`"} | Set an item to drop at a specified slot in a player (or entity)'s inventory |
    
**Feedback Null:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.16+ | v0.0+ | function dev:run/commands/feedback_null | - | Disable the feedback text from function (must be included in the code) |
     
**Stop Item:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.16+ | v0.0+ | function dev:run/commands/item_stop | - | Stop moving item (run as item) |

**Tag Thrower:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.16+ | v0.0+ | function dev:run/commands/tag_thrower | - | Tags thrower with `dev.TempThrower` to be targeted. Must be removed when done (run as item entity)  |

**Tellraw:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.16+ | v0.0+ | function dev:run/commands/tellraw/clear | - | Wipe chat clean of messages |

**Remove:**
| MC Version | DP Update | Command | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| 1.16+ | v0.0+ | function dev:run/commands/remove/entity | - | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| 1.16+ | v0.3.0+ | function dev:run/commands/remove_entity | - | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| 1.16+ | v0.0+ | function dev:run/commands/remove/item | - | Removes 1 from an item's `Count` |
| 1.16+ | v1.3.0+ | function data:run/commands/remove_item | - | Removes 1 from an item's `Count` |
</details>
</details>

<br></br>
### Items 

<details>
<summary> [Expand] </summary>

**MODIFIERS**

**Function:**
| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| 1.20.2+ | v0.3.0+ | dev:function/dye_randomly | Randomly dye an item one of the [dye](https://minecraft.fandom.com/wiki/Dye) colors |
| 1.20.2+ | v0.3.0+ | dev:function/dye_randomly_with_no_dye_option | Randomly dye the item (with a chance at not dying it at all) |

**Set Count:**
| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.0+ | dev:set_count/add_# | Adds to an item's `Count` |
| 1.17+ | v0.0+ | dev:set_count/remove_# | Removes from an item's `Count` |
| 1.17+ | v0.0+ | dev:set_count/set_# | Sets an item's `Count` |

**Set Damage:**
| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.0+ | dev:set_damage/add/... | Adds to an item's damage value |
| 1.17+ | v0.0+ | dev:set_damage/remove/... | Removes an amount from an item's damage value |
    
**Set NBT:**
| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.2+ | dev:set_nbt/display/color/... | Dye item based on [dye](https://minecraft.fandom.com/wiki/Dye) colors |

<br></br>
<br></br>
**NBT TAGS**

**Copy Data:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`entity`:`"..."`, `nbt`:`"..."`}}} | When in entity form copies item from an entity's data |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`item`:`"{...}"`}}} | When in entity form copies item from stored data |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`loot`:`"..."`}}} | When in entity form copies item from loot table |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`loot_table`:`"..."`}}} | When in entity form copies item from loot table |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`nbt`:`"{...}"`}}} | When in entity form copies nbt tags from stored data |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`storage`:`"..."`, `path`:`"..."`}}} | When in entity form copies item from an storage's data |

**Delete:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.2+ | {data:{`delete:1b`}} | Item gets deleted when in its entity form |

**Effects:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0 to v0.2 | {data:{Effects:[{`id:"dev:preset"`, `item`:`"#ANY_VANILLA_ITEM"`}]}} | Copies the effects of vanilla foods when consumed |
| 1.16+ | v1.3.0+ | {data:{Effects:[{`id:"data:preset"`, `item`:`"#ANY_VANILLA_ITEM"`}]}} | Copies the effects of vanilla foods when consumed |
| 1.16+ | v0.0+ | {data:{Effects:[{`id:"minecraft:saturation"`, `lvl`:`<1 to 255>`}]}} | Adds saturation when consumed |

**Fireproofing:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17 to 1.20.2 | v0.0 to v0.1 | {data:{`Fireproof:1b`}} | Turns into `netherite_scrap` when on fire; returns to normal in your inventory |
| 1.17 to 1.20.2 | v0.2 only | {data:{`fireproof:1b`}} | Turns into `netherite_scrap` when on fire; returns to normal in your inventory |
| 1.20.2+ | v1.3.0+ | {data:{`fireproof:1b`}} | Makes item invulnerable when set on fire |
| 1.17 to 1.20.2 | v0.0 to v0.1 | {data:{`FireCMD`:`...`}} | Sets `custom_model_data` of the temporary `netherite_scrap` |
| 1.17 to 1.20.2 | v0.2 only | {data:{`fire_cmd`:`...`}} | Sets `custom_model_data` of the temporary `netherite_scrap` |

**Inventory Drop**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.2+ | {data:{`inv_drop:1b`}} | The item falls out of the player's inventory |

**No Equip:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.2+ | {data:{`no_equip:1b`}} | Prevents item from being worn by entities

**No Fuel:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17 to 1.20.2 | v0.2 only | {data:{`no_burn:1b`}} | Prevents item from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |
| 1.20.2+ | v1.3.0+ | {data:{`no_fuel:1b`}} | Prevents item from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |

**Original Name:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.0+ | {display:{`OriginalName`:`'{"...":"..."}'`}} | If item's `display` name matches this value it will not show up when placed in an item frame |

**Return Item:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0 to v0.2 | {data:{`ReturnItem`:`"minecraft:bowl"`}} <br>{data:{`ReturnItem`:`"minecraft:bucket"`}}</br> <br>{data:{`ReturnItem`:`"minecraft:glass_bottle"`}}</br> <br>{data:{`ReturnItem`:`"minecraft:stick`"}}</br> | Returns a specified item when consumed |
| 1.16+ | v1.3.0+ | {data:{`return_item`:`"minecraft:bowl"`}} <br>{data:{`return_item`:`"minecraft:bucket"`}}</br> <br>{data:{`return_item`:`"minecraft:glass_bottle"`}}</br> <br>{data:{`return_item`:`"minecraft:stick`"}}</br> | Returns a specified item when consumed |

**Run Command**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.20.2+ | v1.3.0+ | {data:{`run_command`:"`...`"}} | Runs a command when the item is spawned |

**Summon:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.2 only | {`summon`:`"..."`} | Summon an `entity` in the place of the `item` when thrown |
| 1.20.2+ | v1.3.0+ | {data:{summon:{`copy_motion:1b`}}} | Copies motion data of the item to spawned entity (optional) |
| 1.20.2+ | v1.3.0+ | {data:{summon:{`position`:`"..."`}}} | Specifies a location for the entity summoned to spawn at (optional) |
| 1.20.2+ | v1.3.0+ | {data:{summon:{`type`:`"..."`}}} | Summon any `entity` in place of the `item` when thrown |

**Use:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.20.2+ | v1.3.0+ | {data:{use:{`delete:1b`}}} | Deletes item after it has been used |
| 1.20.2+ | v1.3.0+ | {data:{use:{`disable_riding:1b`}}} | Disables the ability to mount while holding this item (optional) |
| 1.20.2+ | v1.3.0+ | {data:{use:{`hand`:"`mainhand\|offhand`"}}} | Restricts use command to a specific hand (optional) |
| 1.20.2+ | v1.3.0+ | {data:{use:{`loot`:`"..."`}}} | Summons items from a loot table |
| 1.20.2+ | v1.3.0+ | {data:{use:{`loot_table`:`"..."`}}} | Summons items from a loot table |
| 1.20.2+ | v1.3.0+ | {data:{use:{`run_command`:`"..."`}}} | Runs a command when the item has been used |

*The hand of the last item that ran a "use" can be checked with the scoreboard: `dev.HandUsed`*


</details>
    
<br></br>
### Objectives

<details>
<summary> [Expand] </summary>

**Attributes:**
| MC Version | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.1 | `dev.MaxHealth` | Modify the max_health [attribute](https://minecraft.fandom.com/wiki/Attribute) of player. Use `/function dev:run/entities/player/attributes/max_health/recalculate` to update |

**Display Light:**
| MC Version | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| 1.20+ | v0.2+ | `dev.DsplLight` | Set [display](https://minecraft.fandom.com/wiki/Display) entity's [light level](https://minecraft.fandom.com/wiki/Light) based on surroundings instead of location. Set to -1 to initialize

**Set Light:**
| MC Versions | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.0 | `dev.SetLight` | Set a [light block](https://minecraft.fandom.com/wiki/Light_Block) where the entity is standing (light level depends on the score)

</details>

<br></br>
### Predicates

<details>
<summary> [Expand] </summary>

**Attributes:**
| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0 | `dev:entity_properties/attributes/...` | Checks if entity has a specified attribute |

**Block is lit:**
| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.2+ | `dev:location_check/is_lit` | Checks if block state at current location is `lit=true` |

**Effects:**
| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0 | `dev:entity_properties/effects/...` | Checks if entity has specified potion effect |

**Flags:**
| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.2+ | `dev:entity_properties/flags/has_been_bred` | Checks if mob has been bread within the last tick |
| 1.16+ | v0.1+ | `dev:entity_properties/flags/is_baby` | Checks if mob is in its baby form |
| 1.16+ | v0.1+ | `dev:entity_properties/flags/is_dead` | Checks if a player is dead |
| 1.16+ | v0.1+ | `dev:entity_properties/flags/is_hurt` | Checks if mob has been hurt |
| 1.16+ | v0.1+ | `dev:entity_properties/flags/is_moving` | Checks if mob is moving |
| 1.16+ | v0.0+ | `dev:entity_properties/flags/is_riding` | Checks if player is currently riding something |
| 1.16+ | v0.1+ | `dev:entity_properties/flags/is_sitting` | Checks if mob is sitting down |
| 1.16+ | v0.1+ | `dev:entity_properties/flags/is_sneaking` | Checks if player is pressing SHIFT |

**In Void:**
| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `dev:location_check/in_void` | Checks if current location is in the void |


**Light Level:**
| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `dev:location_check/light/is_`... | Checks if the current location's light level is a specific value |
| 1.16+ | v0.0+ | `dev:location_check/light/max_`... | Checks if the current location's light level is equal to or under a specific value |
| 1.16+ | v0.0+ | `dev:location_check/light/min_`... | Checks if the current location's light level is equal to or above a specific value |

**Random Chance:**
| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `dev:random_chance/#_of_#` | Is randomly true between two values (1 to 20) | 
</details>

<br></br>
<br></br>
# Settings & Commands

<details>
<summary> [Expand] </summary>

### Settings:
| Pack Version | Command | Macro Arguments |
| :-: | :- | :-: |
| v0.0 to v0.1 | function dev:settings | - |
| v0.2 only | function settings:data_api | - |
| v1.3.0+ | function gamerule:data_api/developer_mode | {`set`:"<`true\|false`>"} |

### Uninstall:
| Pack Version | Command |
| :-: | :- |
| v0.0 to v0.1 | `/function uninstall:developer_resources`
| v0.2+ | `/function uninstall:data_api` |

</details>
<br></br>
<br></br>

# History

<details>
<summary> [Expand] </summary>

| Version ID | Release Date | Changelog |
| :- | :- | :-: |
|1.19v0.0| Jun-6th-2023 | **MISC:**<br>Launched "Developer Resources" • Added `settings book`</br><br></br> <br>**FUNCTIONS:**</br><br>Added `disable_connected_hoppers` • Added `feedback_null` • Added `item_stop` • Added `remove/...` • Added `tag_thrower` • Added `tellraw/clear`</br><br></br> <br>**ITEM MODIFIERS:**</br><br>Added `set_count/...` • Added `set_damage/...`</br><br></br> <br>**ITEM NBT TAGS:**</br><br>Added `Duarbility` • Added `Effects` • Added `Enchantments` • Added `Fireproof` • Added `OriginalName` • Added `ReturnItem`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.SetLight`</br><br></br> <br>**PREDICATES:**</br><br>Added `effects/...` • Added `has_inventory_space` • Added `is_riding` • Added `is_sneaking` • Added `in_void` • Added `light/...` • Added `random_chance/...`</br> |
| 1.20v0.1 | Jun-12th-2023 | **MISC:**<br>Added `Custom Mob Support`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.MaxHealth`</br><br></br> <br>**PREDICATES:**</br><br>Added `is_baby` • Added `is_dead` • Added `is_hurt` • Added `is_moving` • Added `is_sitting`</br>  |
| 1.20v0.2 | Nov-8th-2023 | **MISC:**<br>Renamed to "Data API" • Moved settings command</br><br></br> <br>**BLOCKS:** Added customizable GUIs • Converted [`#campfires`, `#cauldrons`, `crafting_table`, `composter`, `fletching_table`, `#furnaces`, `smithing_table`] into targetable entities</br><br></br> <br>**FUNCTIONS:**</br><br>Added `copy/name_to_customname` • Added `copy/entity_data` • Added `copy/entity_data_from_tag` • Added `drop_item/...`</br><br></br> <br>**ITEMS & MODIFIERS:**</br><br>Added nbt tag `CustomHatData` • Added nbt tag `delete:1b` • Added nbt tag `inv_drop:1b` • Added nbt tag `no_equip:1b` • Added nbt tag `summon` • Added modifier `dev:set_nbt/display/color/...` • Renamed nbt tag `NoBurn:1b` to `no_burn:1b`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.DsplLight` • Removed `dev.Effect`</br><br></br> <br>**PREDICATES:**</br><br>Added `dev:location_check/is_lit` • Added `dev:entity_properties/attributes/...` • Added `dev:entity_properties/flags/has_been_bred`</br>|
| 1.20v1.3.0 | TBA | TBA |
</details>
<br></br>
<br></br>