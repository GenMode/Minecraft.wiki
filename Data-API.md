# About
*Welcome to the Data API wiki*
|Dev Resources|
|:-:|
|[![](https://i.imgur.com/72Cmru1.png "Title card for Data API")](https://i.imgur.com/SJ2MbW1) <br></br> <br>**Edition:** [Java Edition](https://minecraft.fandom.com/wiki/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Type:** [Datapack](https://minecraft.fandom.com/wiki/Data_pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Release Date:** `June 6, 2023`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Latest Update:** [v0.2](https://modrinth.com/datapack/developer-resources/version/0.2)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Versions:**</br> <br>[1.16](https://minecraft.fandom.com/wiki/Java_Edition_1.16) - [1.20](https://minecraft.fandom.com/wiki/Java_Edition_1.20)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Dependencies:**</br> <br>`None`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Downloads:**</br> <br>• [CurseForge](https://legacy.curseforge.com/minecraft/mc-mods/data-api)</br> <br>• [Modrinth](https://modrinth.com/datapack/developer-resources)</br> <br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-developer-resources/)</br>|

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
| `1.17 to 1.20.2` | `v0.2` | {data:{Durability:{`Dbt`:`#`}}} | Sets the custom [durability](https://minecraft.fandom.com/wiki/Durability) of an item |
| `1.20.2+` | `v1.3.0+` | {data:{CustomDurabilityData:{`durability`:`#`}}} | Sets the custom [durability](https://minecraft.fandom.com/wiki/Durability) of an item |
| `1.17 to 1.20.2` | `v0.2` | {data:{Durability:{`BaseDbt`:`#`}}} | Sets the vanilla [durability](https://minecraft.fandom.com/wiki/Durability) of an item (OPTIONAL) |
| `1.20.2+` | `v1.3.0+` | {data:{CustomDurabilityData:{`base_durability`:`#`}}} | Sets the vanilla [durability](https://minecraft.fandom.com/wiki/Durability)` of an item (OPTIONAL) |
</details>

<details>
<summary> Custom Enchantments </summary>
This fixes enchantments from clearing after an item is modified by re-adding them to the `Enchantments:[...]` item tag. This does not decide an enchantment's functionality or anything other than that

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17+` | `v0.0+` | {data:{`Enchantments`:`[{...}]`}} | Fixes enchantments clearing by re-adding them to the `Enchantments:[...]` tag <br></br><br>Can use the following parameters:</br><br>`{id:"..."}`, `{lvl:#}`, `{Name:'{"...":"..."}'}`
</details>

<details>
<summary> Custom GUIs </summary><blockquote>

These cutom GUIs are very modular and they only require you to have one [Barrel](https://minecraft.fandom.com/wiki/Barrel) and one [Marker](https://minecraft.fandom.com/wiki/Marker) in the same location. 
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1664710065658511362 "Datapack Gen (Twitter)")

<details>
<summary> Scores: (run as Marker) </summary>

| MC Version | DP Update | Objective | Value | Description |
| :-: | :-: | :-: | :-: | :- |
| `1.17+` | `v0.2+` | dev.GUI | -1 | Manually initializes a GUI page, making the items present in the barrel unremovable by the player |
| `1.17+` | `v0.2+` | dev.GUI | 0 | Sets the GUI to an "Editing..." page allowing for the creation of more pages |
| `1.17+` | `v0.2` | dev.GUI | 1..9 | Sets the GUI to a page with a corresponding id |
| `1.20.2+` | `v1.3.0+` | data.GUI | 1.. | Sets the GUI to a page with a corresponding id |
| `1.17+` | `v0.2` | dev.GUIbutton | 0..26 | Is activated when a player interacts with a `GUI:"button"` item. The score corresponds to which slot the `button` was located in |
| `1.20.2+` | `v1.3.0+` | data.GUIbutton | 0..26 | Is activated when a player interacts with a `GUI:"button"` item. The score corresponds to which slot the `button` was located in |
</details>

<details>
<summary> Tags: (run as Marker) </summary>

| MC Version | DP Update | Item NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | data:{GUI:[{`page`:<`1 to 9`>}]} | **REQUIRED!!!!!** Specifies the id for a GUI page |
| `1.20.2+` | `v1.3.0+` | data:{GUI:[{`page`:`#`}]} | **REQUIRED!!!!!** Specifies the id for a GUI page |
| `1.17+` | `v0.2` | data:{GUI:[{page:#, `ItemCount`:`#`}]} | **REQUIRED!!!!!** Must match the number of GUI items |
| `1.20.2+` | `v1.3.0+` | data:{GUI:[{page:#, `item_count`:`#`}]} | **REQUIRED!!!!!** Must match the number of GUI items |
| `1.17+` | `v0.2+` | data:{GUI:[{page:#, Items:[{Slot:#, Item:{tag:{data:{`GUI:1b`}}}}]}]} | Sets an item in a storage to a GUI item |
| `1.17+` | `v0.2+` | data:{GUI:[{page:#, Items:[{Slot:#, Item:{tag:{data:{`GUI:"button"`}}}}]}]} | Sets an item in a storage to a GUI button. When interacted with it will run a scoreboard update |
| `1.17 to 1.20.2` | `v0.2` | data:{GUI:[{page:#, `ConvertData:1b`}]} | Sets a page to add temporary NBT tags under `{data:{OreDict:[...]}}` to aid in detection |
| `1.20.2+` | `v1.3.0+` | data:{GUI:[{page:#, `convert_data:1b`}]} | Sets a page to add temporary NBT tags under `{data:{OreDict:[...]}}` to aid in detection |
| `1.17 to 1.20.2` | `v0.2` | data:{GUI:[{page:#, `DefaultHome:1b`}]} | Specified page is returned to when barrel is closed |
| `1.20.2+` | `v1.3.0+` | data:{GUI:[{page:#, `default_home:1b`}]} | Specified page is returned to when barrel is closed |
| `1.17 to 1.20.2` | `v0.2` | data:{GUI:[{page:#, `KeepItems:1b`}]} | Items are no longer returned to a player's inventory when  swapping to the specified page unless the location of an item conflicts with the other page's GUI |
| `1.20.2+` | `v1.3.0+` | data:{GUI:[{page:#, `keep_items:1b`}]} | Items are no longer returned to a player's inventory when swapping to the specified page unless the location of an item conflicts with the other page's GUI |
| `1.17 to 1.20.2` | `v0.2` | data:{GUI:[{page:#, `RetrunItems:1b`}]} | Items are returned to a player's inventory when barrel is closed |
| `1.20.2+` | `v1.3.0+` | data:{GUI:[{page:#, `return_items:1b`}]} | Items are returned to a player's inventory when barrel is closed |
| `1.17 to 1.20.2` | `v0.2` | data:{GUI:[{page:#, `StoreItems:1b`}]} | Items placed in the barrel's inventory will be stored in the GUI page when swapping to other pages |
| `1.20.2+` | `v1.3.0+` | data:{GUI:[{page:#, `store_items:1b`}]} | Items placed in the barrel's inventory will be stored in the GUI page when swapping to other pages |
</details>

<details>
<summary> Functions: (run as Marker) </summary>

| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | `/function dev:run/blocks/containers/gui/drop_items` | Clears all GUIs and drops all non-GUI items stored in the marker |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/remove` | Clears all GUIs and drops all non-GUI items stored in the marker |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/switch_pages` {`pageA`:`#`, `pageB`:`#`} | Switches the id of both pages (also works with empty page slots) |
| `1.17 to 1.20.2` | `v0.2` | `/function dev:run/blocks/containers/gui/pages/remove/page_#` | Removes specified GUI page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/remove_page` {`page`:`#`} | Removes specified GUI page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/set_button` {`page`:`#`, `slot`:`#`} | Sets a specific `slot` in a specific page as a GUI `button` |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/remove_button` {`page`:`#`, `slot`:`#`} | Removes a `button` from a specific `slot` on a specific page |
| `1.17 to 1.20.2` | `v0.2` | `/function dev:run/blocks/containers/gui/pages/set_to_convert_nbt/page_#` | Sets the nbt tag `ConvertData:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/set_to_convert_data` {`page`:`#`} | Sets the nbt tag `convert_data:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/remove_convert_data` {`page`:`#`} | Removes the nbt tag `convert_data:1b` from specified page |
| `1.17 to 1.20.2` | `v0.2` | `/function dev:run/blocks/containers/gui/pages/set_as_home/page_#` | Sets the nbt tag `DefaultHome:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/set_as_default_home` {`page`:`#`} | Sets the nbt tag `default_home:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/remove_default_home` | Removes the nbt tag `default_home:1b` from all pages |
| `1.17 to 1.20.2` | `v0.2` | `/function dev:run/blocks/containers/gui/pages/set_to_keep_items/page_#` | Sets the nbt tag `KeepItems:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/set_to_keep_items` {`page`:`#`} | Sets the nbt tag `keep_items:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/remove_keep_items` {`page`:`#`}  | Removes the nbt tag `keep_items:1b` from specified page |
| `1.17 to 1.20.2` | `v0.2` | `/function dev:run/blocks/containers/gui/pages/set_to_return_items/page_#` | Sets the nbt tag `ReturnItems:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/set_to_return_items` {`page`:`#`} | Sets the nbt tag `return_items:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/remove_return_items` {`page`:`#`}  | Removes the nbt tag `return_items:1b` from specified page |
| `1.17 to 1.20.2` | `v0.2` | `/function dev:run/blocks/containers/gui/pages/set_as_storage/page_#` | Sets the nbt tag `ReturnItems:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/set_as_storage` {`page`:`#`} | Sets the nbt tag `return_items:1b` on specified page |
| `1.20.2+` | `v1.3.0+` | `/function data:run/blocks/containers/gui/pages/remove_storage` {`page`:`#`}  | Removes the nbt tag `return_items:1b` from specified page |
</details>
</details>

<details>
<summary> Custom Hats </summary>

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| `1.17+` | `v0.2+` | {data:{CustomHatData:{`hat_<on\|off>`:`{...}`}}} | Sets the data for an item when on/off the player's head <br></br><br>Can use the following parameters:</br><br>`{id:"..."}` & `{CustomModelData:#}` |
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
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"fallback"`, `item:{...}` }]}}} | Swaps to data if all other conditions fail |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {data:{CustomEntityData:{standing:{`id:"..."`, `CustomModelData:...`} }}} | Swaps to model when base mob is standing |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"standing"`, `item:{...}`}]}}} | Swaps to model when base mob is standing |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {data:{CustomEntityData:{sitting:{`id:"..."`, `CustomModelData:...`} }}} | Swaps to model when base mob is sitting |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"sitting"`, `item:{...}`}]}}} | Swaps to model when base mob is sitting |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"suffocating"`, `item:{...}` }]}}} | Swaps to model when base mob is outside of water |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {data:{CustomEntityData:{walking:{`id:"..."`, `CustomModelData:...`} }}} | Swaps to model when base mob is moving |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"moving"`, `item:{...}`}]}}} | Swaps to model when base mob is moving |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {data:{CustomEntityData:{hurt:{`id:"..."`, `CustomModelData:...`}}}} | Swaps to model when base mob is hurt |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[`model:"hurt"`, `item:{...}` }]}}} | Swaps to model when base mob is hurt |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"sitting_hurt"`, `item:{...}`}]}}} | Swap to model when base mob is hurt while sitting 
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"suffocating_hurt"`}]}}} | Swap to model when base mob is hurt while outside of water |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {data:{CustomEntityData:{death:[{`Frame:1b to 4b`, `id:"..."`, `CustomModelData:...`}]}}} | Swaps into 4 frames of models when base mob dies |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"dead"`, `frames:[{item:{...}}, ...]`]}}} | Swaps into frames when base mob dies |
| `1.20.2+` | `v1.3.0+` | {data:{CustomEntityData:{animations:[{`model:"suffocating_dead"`, `frames:[{item:{...}}, ...]`]}}} | Swaps into frames when base mob dies while outside water |
</details>

<details>
<summary> Custom NBT Smelting </summary>

Merges nbt to an item's smelting output. `(Note: items won't continue smelting unless they have a valid output)`
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1751795617951879597)

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| `N/A` | `Demo Vid` | {data:{smelt_data:{`item`:`{...}`}}} | Merges item data to output when smelted  |
| `1.20.2+` | `v1.3.0+` | {data:{CustomSmeltData:{`item`:`{...}`}}} | Merges item data to output when smelted |
| `1.20.2+` | `v1.3.0+` | {data:{CustomSmeltData:{`entity:"..."`, `nbt:"..."`}}} | Merges output data with entity path when smelted |
| `1.20.2+` | `v1.3.0+` | {data:{CustomSmeltData:{`loot`:`"..."`}}} | Merges item data from loot table to output when smelted |
| `1.20.2+` | `v1.3.0+` | {data:{CustomSmeltData:{`loot_table`:`"..."`}}} | Merges item data from loot table to output when smelted |
| `1.20.2+` | `v1.3.0+` | {data:{CustomSmeltData:{`storage:"..."`, `nbt:"..."`}}} | Merges output data with storage path when smelted |
</details>



<br></br>
### Blocks

<details>
<summary> Block Entities </summary>

Minecraft [blocks](https://minecraft.fandom.com/wiki/Block) can't be targeted in a range or have their location selected. Now when placing down some blocks a Marker will also be placed on its location as well. The Marker can be selected by its nbt data: `@e[type=minecraft:marker, nbt={data:{BlockID:"..."}}]

| MC Version | DP Update | Block |
| :-: | :-: | :-: |
| `1.17+` | `v0.2+` | [#Campfires](https://minecraft.fandom.com/wiki/Campfire) |
| `1.17+` | `v0.2+` | [Cauldrons](https://minecraft.fandom.com/wiki/Cauldron)  |
| `1.17+` | `v0.2+` | [Crafting Table](https://minecraft.fandom.com/wiki/Crafting_Table) |
| `1.17+` | `v0.2+` | [Fletching Table](https://minecraft.fandom.com/wiki/Fletching_Table) |
| `1.17+` | `v0.2+` | [#Furnaces](https://minecraft.fandom.com/wiki/Furnace) |
| `1.17+` | `v0.2+` | [Smithing Table](https://minecraft.fandom.com/wiki/Smithing_Table) |
</details>



<br></br>
### Functions

<details>
<summary> Calculate </summary>

| MC Version | DP Update | Function | Description | Macro Arguments |
| :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/calculate | Calculates a `number` from `inputs`. Arguments are assumed to be `"0"` if not specified. <br></br><br>All inputs including the output can use the following paramaters:</br> <br>`Integer #`, `{block:"...", nbt:"..."}`, `{entity:"...", nbt:"..."}`, `{score:{name:"...", objective:"..."}}`, `{storage:"...", nbt:"..."}`, & `{min:#, max:#}` | {args:{`input`:`...`}}, <br></br><br>{args:{`input2`:`...`}}</br>, <br></br><br>{args:{`operation`:`<add\|subtract\|multiply\|divide\|square\|square_root>`}}</br>, <br></br><br>{args:{`output`:`...`}}</br>, |
</details>

<details>
<summary> Disable Feedback </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/feedback_null | Disable the feedback text from a function (must be included in the code) |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/feedback_null | Disable the feedback text from a function (must be included in the code) |
</details>

<details>
<summary> Drop Item </summary>

| MC Version | DP Update | Function | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:run/commands/drop_item/`armor`\|`container`\|`weapon`.`...` | | Set an item to drop at a specified slot in a player (or entity)'s inventory |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/drop_item | {slot:"`<armor\|container\|weapon>`.`...`"} | Set an item to drop at a specified slot in a player (or entity)'s inventory |
</details>

<details> 
<summary> Remove Entity </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/remove/entity | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/remove_entity | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/remove/item | Removes 1 from an item entity's `Count` |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/remove_item | Removes 1 from an item entity's `Count` |
</details>

<details>
<summary> Tag Thrower </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/tag_thrower | Tags thrower with `dev.TempThrower` to be targeted. Must be removed when done (run as item entity)  |
| `1.20.2+` | `VANILLA` | REMOVED | Made obsolete by `macros` |
</details>



<br></br>
### Item Modifiers

<details>
<summary> Functions </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0+` | data_api:function/dye_randomly | Randomly dye an item one of the [dye](https://minecraft.fandom.com/wiki/Dye) colors |
| `1.17 to 1.20.2` | `v0.2` | dev:set_nbt/display/color/... | Dye item based on [dye](https://minecraft.fandom.com/wiki/Dye) colors |
| `1.20.2+` | `v1.3.0+` | data_api:function/set_color/... | Dye item based on [dye](https://minecraft.fandom.com/wiki/Dye) colors |
</details>

<details>
<summary> Set Count </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.2` | dev:set_count/`<add\|remove\|set>`_# | Adds, removes, or sets an item's `Count` nbt |
| `1.20.2+` | `v1.3.0+` | data_api:set_count/`<add\|remove\|set>`/... | Adds, removes, or sets an item's `Count` nbt |
</details>

<details>
<summary> Set Damage </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.17+` | `v0.0+` | dev:set_damage/add/... | Adds to an item's damage value |
| `1.17+` | `v0.0+` | dev:set_damage/remove/... | Removes an amount from an item's damage value |
</details>



<br></br>
### NBT Tags

<details>
<summary> Copy Data </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0+` | {data:{`copy_data`:`{...}`}} | When dropped or spawned the item will copy from the data provided <br></br><br>Can use the following parameters:</br><br>`{block:"", nbt:"..."}`, `{entity:"", nbt:"..."}`, `{id:"..."}`, `{loot:"..."}`, `{storage:"..."}`, `{nbt:"..."}` |
</details>

<details>
<summary> Delete </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16+` | `v0.2+` | {data:{`delete:1b`}} | Item gets deleted when in it's dropped or spawned |
</details>


<details>
<summary> Drop From Inventory </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17+` | `v0.2+` | {data:{`inv_drop:1b`}} | The item falls out of the player's inventory |
</details>

<details>
<summary> Effects </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | {data:{Effects:[{`id:"dev:preset"`, `item`:`"#ANY_VANILLA_ITEM"`}]}} | Copies the effects of vanilla foods when consumed |
| `1.20.2+` | `v1.3.0+` | {data:{Effects:[{`id:"data_api:preset"`, `item`:`"#ANY_VANILLA_ITEM"`}]}} | Copies the effects of vanilla foods when consumed |
| `1.16+` | `v0.0+` | {data:{Effects:[{`id:"minecraft:saturation"`, `lvl`:`<1 to 255>`}]}} | Adds saturation when consumed |
</details>

<details>
<summary> Fireproofing </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.1` | {data:{`FireCMD`:`...`}} <br>{data:{`Fireproof:1b`}}</br> | Sets `custom_model_data` of the temporary `netherite_scrap` <br>Turns into `netherite_scrap` when on fire; returns to normal in your inventory</br> |
| `1.17 to 1.20.2` | `v0.2` | {data:{`fire_cmd`:`...`}} <br>{data:{`fireproof:1b`}}</br> | Sets `custom_model_data` of the temporary `netherite_scrap` <br>Turns into `netherite_scrap` when on fire; returns to normal in your inventory</br> |
| `1.20.2+` | `v1.3.0+` | {data:{`fireproof:1b`}} | Makes item `invulnerable` when set on fire |
</details>

<details>
<summary> Original Name </summary>

**Original Name:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17+` | `v0.0+` | {display:{`OriginalName`:`'{"...":"..."}'`}} | If item's `display` name matches this value it will not show up when placed in an item frame |
</details>

<details>
<summary> Prevent Equipping </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17+` | `v0.2+` | {data:{`no_equip:1b`}} | Prevents item from being worn by entities |
</details>

<details>
<summary> Prevent Fuel Use </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data:{`no_burn:1b`}} | Prevents item from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |
| `1.20.2+` | `v1.3.0+` | {data:{`no_fuel:1b`}} | Prevents item from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |
</details>

<details>
<summary> Prevent Stacking </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0+` | {data:{`no_stack:1b`}} | Prevents an item from stacking with other items of the same kind |
</details>

<details>
<summary> Return Item </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | {data:{`ReturnItem`:`"..."`}} | Returns a specified item when consumed <br></br><br>Can use the following values:</br><br>`minecraft:bowl`, `minecraft:bucket`, `minecraft:glass_bottle`, `minecraft:stick`</br> |
| `1.20.2+` | `v1.3.0+` | {data:{`return_item`:`"..."`}} | Returns a specified item when consumed <br></br><br>Can use the following values:</br><br>`minecraft:bowl`, `minecraft:bucket`, `minecraft:glass_bottle`, `minecraft:stick`</br>  |
</details>

<details>
<summary> Run Command </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0+` | {data:{`run_command`:"`...`"}} | Runs a command when the item is dropped or spawned |
</details>

<details>
<summary> Summon </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.2` | {`summon`:`"..."`} | Summons an `entity` when the item is dropped or spawned |
| `1.20.2` | `v1.3.0+` | {data:{`summon`:`{...}`}} | Summons an `entity` when the item is dropped or spawned <br></br><br>Can use the following parameters:</br><br>`{type:"..."}`, `{nbt:"..."}`, `{position:"..."}`</br> |
</details>

<details>
<summary> Use </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0+` | {data:{`use`:`{...}`}} | Sets a use function for an item <br></br><br>Can use the following parameters:</br><br>`{delete:1b}`, `{disable_riding:1b}`, `{hand:"<mainhand\|offhand>"}`, `{run_command:"..."}` |

*The hand of the last item that ran a "use" can be checked with the scoreboard objective: `item.HandUsed`*
</details>



<br></br>
### Scoreboard Objectives

<details>
<summary> Attributes </summary>

| MC Version | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.17+` | `v0.1` | dev.MaxHealth | Modify the max_health [attribute](https://minecraft.fandom.com/wiki/Attribute) of player. Use `/function dev:run/entities/player/attributes/max_health/recalculate` to update |
</details>

<details>
<summary> Display Light </summary>

| MC Version | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.20+` | `v0.2+` | dev.DsplLight | Set [display](https://minecraft.fandom.com/wiki/Display) entity's [light level](https://minecraft.fandom.com/wiki/Light) based on surroundings instead of location. Set to -1 to initialize |
</details>

<details>
<summary> Set Light </summary>

| MC Versions | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.2` | dev.SetLight | Set a [light block](https://minecraft.fandom.com/wiki/Light_Block) where the entity is standing; level depends on the score |
| `1.20.2+` | `v1.3.0+` | set.Light | Set a [light block](https://minecraft.fandom.com/wiki/Light_Block) where the entity is standing; level depends on the score |
</details>



<br></br>
### Predicates

<details>
<summary> Attributes </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16+` | `v0.0` | dev:entity_properties/attributes/... | Checks if entity has a specified [attribute](https://minecraft.fandom.com/wiki/Attribute) |
</details>

<details>
<summary> Effects </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:entity_properties/effects/... | Checks if entity has specified potion effect |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/effects/... | Checks if entity has specified potion effect |
</details>

<details>
<summary> Flags </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.2` | dev:entity_properties/flags/has_been_bred | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) has been bread within the last tick |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/has_been_bred | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) has been bread within the last tick |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | dev:entity_properties/flags/is_baby | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) is in its baby form |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_baby | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) is in its baby form |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | dev:entity_properties/flags/is_dead | Checks if a [player](https://minecraft.fandom.com/wiki/Player) is dead |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_dead | Checks if a [player](https://minecraft.fandom.com/wiki/Player) is dead |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | dev:entity_properties/flags/is_hurt | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) has been hurt |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_hurt | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) has been hurt |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | dev:entity_properties/flags/is_moving | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) is moving |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_moving | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) is moving |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_on_fire | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) is burning |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:entity_properties/flags/is_riding | Checks if [player](https://minecraft.fandom.com/wiki/Player) is currently riding something |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_riding | Checks if [player](https://minecraft.fandom.com/wiki/Player) is currently riding something |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | dev:entity_properties/flags/is_sitting | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) is sitting down |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_sitting | Checks if [mob](https://minecraft.fandom.com/wiki/Mob) is sitting down |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | dev:entity_properties/flags/is_sneaking | Checks if [player](https://minecraft.fandom.com/wiki/Player) is pressing SHIFT |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_sneaking | Checks if [player](https://minecraft.fandom.com/wiki/Player) is pressing SHIFT |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_sprinting | Checks if [player](https://minecraft.fandom.com/wiki/Player) is sprinting |
| `1.20.2+` | `v1.3.0+` | data_api:entity_properties/flags/is_swimming | Checks if [player](https://minecraft.fandom.com/wiki/Player) is swimming |
</details>

<details>
<summary> Light Level </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16+` | `v0.0+` | dev:location_check/light/`<is\|max\|min>`_`...` | Checks if the current location's light level is either a specific value, above a specific value, or below a specific value |
</details>

<details>
<summary> Random Chance </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:random_chance/#\_of\_# | Is randomly true between two values (1 to 20) |
| `1.20.2+` | `v1.3.0+` | data_api:random_chance/#\_of\_# | Is randomly true between two values (1 to 20) |
</details>





<br></br>
<br></br>
# Settings & Commands

<details>
<summary> Options </summary>

| Pack Version | Command | Description | Macro Arguments |
| :-: | :- | :- | :-: | 
| `v0.0 to v0.1` | /function dev:settings | Summons settings book | |
| `v0.2` | /function settings:data_api | Summons settings book | |
| `v1.3.0+` | /function gamerule:data_api/developer_mode | Toggles "developer mode" | {`set`:"<`true\|false`>"} |
</details>

<details>
<summary> Uninstall </summary>

| Pack Version | Command |
| :-: | :- |
| `v0.0 to v0.1` | /function uninstall:developer_resources |
| `v0.2+` | /function uninstall:data_api |
</details>





<br></br>
<br></br>
# History

<details>
<summary> [Expand] </summary>

| Version ID | Release Date | Changelog |
| :-: | :-: | :- |
| `1.19v0.0` | `Jun-6th-2023` | **MISC:**<br>Launched "Developer Resources" • Added `settings book`</br><br></br> <br>**FUNCTIONS:**</br><br>Added `disable_connected_hoppers` • Added `feedback_null` • Added `item_stop` • Added `remove/...` • Added `tag_thrower` • Added `tellraw/clear`</br><br></br> <br>**ITEM MODIFIERS:**</br><br>Added `set_count/...` • Added `set_damage/...`</br><br></br> <br>**ITEM NBT TAGS:**</br><br>Added `Duarbility` • Added `Effects` • Added `Enchantments` • Added `Fireproof` • Added `OriginalName` • Added `ReturnItem`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.SetLight`</br><br></br> <br>**PREDICATES:**</br><br>Added `effects/...` • Added `has_inventory_space` • Added `is_riding` • Added `is_sneaking` • Added `in_void` • Added `light/...` • Added `random_chance/...`</br> |
| `1.20v0.1` | `Jun-12th-2023` | **MISC:**<br>Added `Custom Mob Support`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.MaxHealth`</br><br></br> <br>**PREDICATES:**</br><br>Added `is_baby` • Added `is_dead` • Added `is_hurt` • Added `is_moving` • Added `is_sitting`</br>  |
| `1.20v0.2` | `Nov-8th-2023` | **MISC:**<br>Renamed to "Data API" • Moved settings command</br><br></br> <br>**BLOCKS:** Added customizable GUIs • Converted [`#campfires`, `#cauldrons`, `crafting_table`, `composter`, `fletching_table`, `#furnaces`, `smithing_table`] into targetable entities</br><br></br> <br>**FUNCTIONS:**</br><br>Added `copy/name_to_customname` • Added `copy/entity_data` • Added `copy/entity_data_from_tag` • Added `drop_item/...`</br><br></br> <br>**ITEMS & MODIFIERS:**</br><br>Added nbt tag `CustomHatData` • Added nbt tag `delete:1b` • Added nbt tag `inv_drop:1b` • Added nbt tag `no_equip:1b` • Added nbt tag `summon` • Added modifier `dev:set_nbt/display/color/...` • Renamed nbt tag `NoBurn:1b` to `no_burn:1b`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.DsplLight` • Removed `dev.Effect`</br><br></br> <br>**PREDICATES:**</br><br>Added `dev:location_check/is_lit` • Added `dev:entity_properties/attributes/...` • Added `dev:entity_properties/flags/has_been_bred`</br>|
| `1.20v1.3.0` | `TBA` | TBA |
</details>
<br></br>
<br></br>