# About
*Welcome to the Data API wiki*
| Data API |
| :-: |
| [![](https://i.imgur.com/72Cmru1.png "Title card for Data API")](https://i.imgur.com/SJ2MbW1) <br></br> <br>**Edition:** [Java Edition](https://minecraft.fandom.com/wiki/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Type:** [Datapack](https://minecraft.fandom.com/wiki/Data_pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Release Date:** `June 6, 2023`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Latest Update:** [v1.4.1](https://modrinth.com/datapack/developer-resources/version/1.4.1)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Versions:**</br> <br>[1.16](https://minecraft.fandom.com/wiki/Java_Edition_1.16) - [1.20](https://minecraft.fandom.com/wiki/Java_Edition_1.20)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Dependencies:**</br> <br>`None`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Downloads:**</br> <br>• [CurseForge](https://curseforge.com/minecraft/mc-mods/data-api)</br> <br>• [Modrinth](https://modrinth.com/datapack/developer-resources)</br> <br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-developer-resources/)</br> |

This datapack was made when I realized a lot of my API's features should be more accessible to the public. [Minecraft](https://minecraft.fandom.com/wiki/Minecraft) severely lacks tools for developers and with this I hope that issue will be at the very least lessened.





<br></br>
<br></br>
# Features

### Custom Development Support

<details>
<summary> Armor Color </summary>

Stops [shader based](https://jeqo.net/guide/armor/) custom armor textures from breaking when crafted with dyes

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`CustomArmorColor`:`...`}} | Copies to color [nbt tag](https://minecraft.fandom.com/wiki/Tutorials/Command_NBT_tags) when item enters player's inventory |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`custom_armor_color`:`...`}} | Copies to color [nbt tag](https://minecraft.fandom.com/wiki/Tutorials/Command_NBT_tags) when item enters player's inventory |
</details>

<details>
<summary> † Durability </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data:{`Durability`:`{...}`} | Sets custom tool [durability](https://minecraft.fandom.com/wiki/Durability) <br></br><br>Can use the following parameters:</br> <br>`BaseDbt:# (optional)`, `Dbt:#`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`CustomDurabilityData`:`{...}`}} | Sets custom tool [durability](https://minecraft.fandom.com/wiki/Durability) <br></br><br>Can use the following parameters:</br> <br>`base_durability:# (optional)`, `durability:#`</br> |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:max_damage":...` |
</details>

<details>
<summary> † Enchantments </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.4` | `v0.0 to v1.4.1` | {data:{`Enchantments`:`[{...}]`}} | Fixes invalid [enchantment](https://minecraft.fandom.com/wiki/Enchanting) clearing by recopying them to the `Enchantments:[..]` tag. Also adds an enchantment's name to the item's lore <br></br><br>Can use the following parameters:</br><br>`{id:"..."}`, `{lvl:#}`, `{Name:'{"...":"..."}'}` |
| `1.20.5+` | `BROKEN` | REMOVED | `"minecraft:enchantments":{...}` no longer allows for false data |
</details>

<details>
<summary> GUIs </summary>

Requires a [Barrel](https://minecraft.fandom.com/wiki/Barrel) and a [Marker](https://minecraft.fandom.com/wiki/Marker) in the same location
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1664710065658511362 "Datapack Gen (Twitter)")

**Scores: (run as Marker)**
| MC Version | DP Update | Objective | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | dev.GUI | `-1` initializes a gui page with the items inside <br>`0` sets GUI to an "Editing..." page</br> <br>`1..9` swaps to designated page</br> |
| `1.20.2+` | `v1.3.0+` | gui.Page | `-1` initializes a gui page with the items inside <br>`0` sets GUI to an "Editing..." page</br> <br>`1..` swaps to designated page</br> |
| `1.17 to 1.20.2` | `v0.2` | dev.GUIbutton | Is activated when player interacts with a `GUI:"button"`; the score corresponds to the slot the `button` item was in |
| `1.20.2+` | `v1.3.0+` | gui.Button | Is activated when player interacts with a `gui:"button"`; the score corresponds to the slot the `button` item was in |

**NBT Tags: (Item)**
| MC Version | DP Update | Item NBT Tag | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | {data:{`GUI`:`...`}} | Marks the item as a `"gui"` item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`1b`, `"button"` |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`gui`:`...`}} | Marks the item as a `"gui"` item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`1b`, `"button"` |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`gui`:`...`}} | Marks the item as a `"gui"` item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`"button"`, `true` |

| MC Version | DP Update | Marker NBT Tag | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | {data:{`GUI`:`[{...}]`}} | Specifies data for `gui` <br></br><br>Can use the following parameters:</br> <br>`page:1..9 (REQUIRED!!!)`, `ItemCount:# (REQUIRED!!!)`, `Items:[...]`, `CustomName`, `ConvertData:1b`, `DefaultHome:1b`, `KeepItems:1b`, `ReturnItems:1b`, `StoreItems:1b` |
| `1.20.2+` | `v1.3.0+` | {data:{`GUI`:{`Pages:[{...}]`}}}| Specifies data for `gui` <br></br><br>Can use the following parameters:</br> <br>`page:1.. (REQUIRED!!!)`, `Items:[...]`, `CustomName`, `convert_data:1b`, `default_home:1b`, `keep_items:1b`, `return_items:1b`, `store_items:1b` |

**Functions: (run as/at Marker)**
| MC Version | DP Update | Function | Description | Macro Arguments |
| :-: | :-: | :-: | :- | :-: |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/drop_items | Clears all `GUIs` and drops stored items  | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/drop_items | Clears all `GUIs` and drops stored items | |
| `1.20.5+` | `v1.5.0+` | data_api:run/blocks/containers/gui/commands/drop_items | Clears all `GUIs` and drops stored items | |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/custom_gui/pages/remove/page_# | Remove specified `GUI` page | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/remove_page | Remove specified `GUI` page | {page:`1..`} |
| `1.20.5+` | `v1.5.0+` | data_api:run/blocks/containers/custom_gui/commands/remove_page | Remove specified `GUI` page | {page:`1..`} |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/pages/set_`...` | Sets a specific `page` to run a selected task <br></br><br>Can use the following parameters:</br> <br>`to_convert_nbt/page_#`, `as_home/page_#`, `to_keep_items/page_#`, `to_return_items/page_#`, `as_storage/page_#`  | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/toggle_`...` | Sets a specific `page` to run a selected task <br></br><br>Can use the following parameters:</br> <br>`convert_data`, `default_home`, `keep_items`, `return_items`, `store_items | {page:`1..`} |
| `1.20.5+` | `v1.5.0+` | data_api:run/blocks/containers/custom_gui/commands/toggle_`...` | Sets a specific `page` to run a selected task <br></br><br>Can use the following parameters:</br> <br>`convert_data`, `default_home`, `keep_items`, `return_items`, `store_items | {page:`1..`} |
</details>

<details>
<summary> Hats </summary>

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| `1.17 to 1.20.4` | `v0.2 to 1.4.1` | {data:{CustomHatData:{`hat_<on\|off>`:`{...}`}}} | Sets data for an [item](https://minecraft.fandom.com/wiki/Item) when `on/off` a player's head <br></br><br>Can use the following parameters:</br><br>`{id:"..."}` & `{CustomModelData:...}` |
| `1.20.5+` | `v0.5.0+` | {"minecraft:custom_data":{custom_hat_data:{`hat_<on\|off>`:`{...}`}}} | Sets data for an [item](https://minecraft.fandom.com/wiki/Item) when `on/off` a player's head <br></br><br>Can use the following parameters:</br><br>`{id:"..."}` & `{custom_model_data:...}`  |
</details>

<details>
<summary> Mobs </summary>

To make a custom [mob](https://minecraft.fandom.com/wiki/Mob) you need an invisible entity as the `base mob` and another to `display` the model with custom model data
- In `v0.1 to 0.2` the `base mob` and the `display mob` (armor_stand) need to have equal scores on the scoreboard objectives `dev.MobUUID` & `dev.MobUUID2`
- If you name a mob with a [Name Tag](https://minecraft.fandom.com/wiki/Name_Tag) the name will be displayed on the model as well
- In `v1.3.0+` the `display mob` (item_display) is no longer teleported to the `base mob`, it now needs to be riding it instead

**Animations:**

| MC Version | DP Update | NBT Tag | Description | Display Entity |
| :-: | :-: | :-: | :- | :-: |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {ArmorItems:[{}, {}, {}, {tag:{data:{`CustomEntityData`:`{...}`}}}]} | Designates item data for [model](https://minecraft.fandom.com/wiki/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`death:[{Frame:<1-4>b, ...}]`, `hurt:{...}`, `sitting:{...}`, `standing:{...}`, `walking:{...}`</br> | armor_stand |
| `1.20.2+` | `v1.3.0` | {item:{tag:{data:{CustomEntityData:{`animations`:`[{...}]`}}}}} | Designates item data for [model](https://minecraft.fandom.com/wiki/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item:{...}`, `model:"crouching"`, `model:"dead", frames:[{item:{...}, frame:<0-20>}]}`, `model:"dead_suffocating", frames:[{item:{...}, frame:<0-20>}]}`, `model:"fallback"`, `model:"hurt"`, `model:"hurt_suffocating"`, `model:"moving"`, `model:"sitting"`, `model:"sleeping"`, `model:"standing"`, `model:"suffocating"` </br> | item_display |
| `1.20.2 to 1.20.4` | `v1.3.1 to v1.4.1` | {item:{tag:{data:{CustomEntityData:{`animations`:`[{...}]`}}}}} | Designates item data for [model](https://minecraft.fandom.com/wiki/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item:{...}`, `model:"crouching"`, `model:"dead", frames:[{item:{...}, frame:<0-20>}]}`, `model:"fallback"`, `model:"hurt"`, `model:"moving"`, `model:"sitting"`, `model:"sleeping"`, `model:"standing"` </br> | item_display |
| `1.20.5+` | `v1.5.0+` | {item:{components:{"minecraft:custom_data":{custom_entity_data:{`animations`:`[{...}]`}}}}} | Designates item data for [model](https://minecraft.fandom.com/wiki/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item:{...}`, `model:"crouching"`, `model:"dead", frames:[{item:{...}, frame:<0-20>}]}`, `model:"fallback"`, `model:"hurt"`, `model:"moving"`, `model:"sitting"`, `model:"sleeping"`, `model:"standing"` </br> | item_display |

**Other:**

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0` | {data:{`CustomEntityData`:`{...}`}} | Other [tags](https://minecraft.fandom.com/wiki/Tutorials/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.fandom.com/wiki/Mob) <br></br><br>Can use the following parameters:</br><br>`CustomBucketData:{...}` |
| `1.20.2 to 1.20.4` | `v1.3.1 to v1.4.1` | {data:{`CustomEntityData`:`{...}`}} | Other [tags](https://minecraft.fandom.com/wiki/Tutorials/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.fandom.com/wiki/Mob) <br></br><br>Can use the following parameters:</br><br>`CustomBucketData:{...}`, `track_color:1b` |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`custom_entity_data`:`{...}`}} | Other [tags](https://minecraft.fandom.com/wiki/Tutorials/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.fandom.com/wiki/Mob) <br></br><br>Can use the following parameters:</br><br>`custom_bucket_data:{...}`, `track_color:true` |
</details>

<details>
<summary> Music Discs </summary>

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`CustomRecordData`:`{...}`}} | Sets data for custom [music discs](https://minecraft.fandom.com/wiki/Music_Disc) <br></br><br>Can use the following parameters:</br> <br>`Name:'{...}'`, `play:"..."`</br> |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`custom_record_data`:`{...}`}} | Sets data for custom [music discs](https://minecraft.fandom.com/wiki/Music_Disc) <br></br><br>Can use the following parameters:</br> <br>`Name:'{...}'`, `play:"..."`, `stop:"..." (disc's original sound)`</br> |
</details>

<details>
<summary> Smelting Outputs </summary>

Merges nbt to an item's smelting output. `(Note: items won't continue smelting unless they have a valid output)`
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1751795617951879597)

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| `N/A` | `Demo Vid` | {data:{smelt_data:{`item`:`{...}`}}} | Merges [item](https://minecraft.fandom.com/wiki/Item) to output when [smelted](https://minecraft.fandom.com/wiki/Smelting)   |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`CustomSmeltData`:`{...}`}} | Merges data to output when [smelted](https://minecraft.fandom.com/wiki/Smelting) <br></br><br>Can use the following parameters:</br><br>`{block:"", nbt:"..."}`, `{entity:"", nbt:"..."}`, `{id:"..."}`, `{loot:"..."}`, `{storage:"..."}`, `{nbt:"..."}`</br> |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`custom_smelt_data`:`{...}`}} | Merges data to output when [smelted](https://minecraft.fandom.com/wiki/Smelting) <br></br><br>Can use the following parameters:</br><br>`{block:"", nbt:"..."}`, `{entity:"", nbt:"..."}`, `{id:"..."}`, `{loot:"..."}`, `{storage:"..."}`, `{nbt:"..."}`</br> |
</details>



<br></br>
### Blocks

<details>
<summary> Block Entities </summary>

The following [blocks](https://minecraft.fandom.com/wiki/Block) can now be targeted with markers that have nbt data associated with them. 

Minecraft  can't be targeted in a range or have their location selected. Now when placing down some blocks a Marker will also be placed on its location as well. The Marker can be selected by its nbt data

| MC Version | DP Update | Block | Important NBT Data <br>`v1.3.0+` |
| :-: | :-: | :-: | :-: |
| `1.20.2+` | `v1.3.0+` | [#Anvil](https://minecraft.fandom.com/wiki/Anvil) | `{data:{Items:[{...}]}}` |
| `1.17+` | `v0.2+` | [#Campfires](https://minecraft.fandom.com/wiki/Campfire) | `{data:{Items:[{...}]}}` |
| `1.17+` | `v0.2+` | [Cauldrons](https://minecraft.fandom.com/wiki/Cauldron)  | |
| `1.20.2+` | `v1.3.0+` | [Chiseled Bookshelf](https://minecraft.fandom.com/wiki/Chiseled_Bookshelf) | |
| `1.20.2+` | `v1.3.0+` | [Composter](https://minecraft.fandom.com/wiki/Composter) | `{data:{output:{...}}}` |
| `1.17+` | `v0.2+` | [Crafting Table](https://minecraft.fandom.com/wiki/Crafting_Table) | |
| `1.20.2+` | `v1.3.0+` | [Enchanting Table](https://minecraft.fandom.com/wiki/Enchanting_Table) | `{data:{Items:[{...}]}}` |
| `1.17+` | `v0.2+` | [Fletching Table](https://minecraft.fandom.com/wiki/Fletching_Table) | `{data:{Items:[{...}]}}` |
| `1.17+` | `v0.2+` | [#Furnaces](https://minecraft.fandom.com/wiki/Furnace) | `{data:{RecipeUsed:{}}}` |
| `1.20.2+` | `v1.3.0+` | [Jukebox](https://minecraft.fandom.com/wiki/Jukebox) | |
| `1.17+` | `v0.2+` | [Smithing Table](https://minecraft.fandom.com/wiki/Smithing_Table) | `{data:{Items:[{...}]}}` |
</details>



<br></br>
### Functions

<details>
<summary> Attribute </summary>

| MC Version | DP Update | Function | Description | Macro Arguments |
| :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/attribute | Sets an [attribute](https://minecraft.fandom.com/wiki/Attribute) that persists even after death | {`name`:`"..."`, `set`:`...`} |
</details>

<details>
<summary> Calculate </summary>

| MC Version | DP Update | Function | Description | Macro Arguments |
| :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/calculate | Calculates a `number` from `inputs`. Arguments are assumed to be `"0"` if not specified. <br></br><br>All inputs including the output can use the following paramaters:</br> <br>`Integer #`, `{block:"...", nbt:"..."}`, `{entity:"...", nbt:"..."}`, `{score:{name:"...", objective:"..."}}`, `{storage:"...", nbt:"..."}`, & `{min:#, max:#}` | {args:{`input`:`...`}}, <br></br><br>{args:{`input2`:`...`}}</br>, <br></br><br>{args:{`operation`:`<add\|subtract\|multiply\|divide\|square\|square_root>`}}</br>, <br></br><br>{args:{`output`:`...`}}</br>, |
</details>

<details>
<summary> † Disable Feedback </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/feedback_null | Disable the feedback text from a [function](https://minecraft.fandom.com/wiki/Function) (must be included in the code) |
| `1.20.2` | `v1.3.0 to v1.3.1` | data_api:run/commands/feedback_null | Disable the feedback text from a [function](https://minecraft.fandom.com/wiki/Function) (must be included in the code) |
| `1.20.3+` | `BROKEN` | REMOVED | New feedback text now runs before `function` instead of after |
</details>

<details>
<summary> Drop Item </summary>

| MC Version | DP Update | Function | Macro Arguments | Description |
| :-: | :-: | :- | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:run/commands/drop_item/`armor`\|`container`\|`weapon`.`...` | | Set an [item](https://minecraft.fandom.com/wiki/Item) to drop from a specified slot in a player (or entity)'s inventory |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/drop_item | {slot:"`<armor\|container\|weapon>`.`...`"} | Set an [item](https://minecraft.fandom.com/wiki/Item) to drop from a specified slot in a player (or entity)'s inventory |
</details>

<details> 
<summary> Remove Entity </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/remove/entity | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/remove_entity | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/remove/item | Removes 1 from an [item](https://minecraft.fandom.com/wiki/Item) entity's `Count` |
| `1.20.2+` | `v1.3.0+` | data_api:run/commands/remove_item | Removes 1 from an [item](https://minecraft.fandom.com/wiki/Item) entity's `Count` |
</details>

<details>
<summary> † Tag Thrower </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/tag_thrower | Tags an [item](https://minecraft.fandom.com/wiki/Item)'s thrower with `dev.TempThrower` to be targeted. Must be removed when done (run as item entity)  |
| `1.20.2+` | `VANILLA` | REMOVED | Made obsolete by `macros` |
</details>



<br></br>
### Item Modifiers

<details>
<summary> Dye Randomly </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0+` | data_api:function/dye_randomly | Randomly dye an item one of the [dye](https://minecraft.fandom.com/wiki/Dye) colors |
</details>

<details>
<summary> Food Presets </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.20.5+` | `v1.5.0+` | minecraft:food_preset/... | Sets the `"minecraft:food"` data of a [food](https://minecraft.fandom.com/wiki/Food) item from vanilla minecraft |
</details>

<details>
<summary> Set Color </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:set_nbt/display/color/... | Dye item based on [dye](https://minecraft.fandom.com/wiki/Dye) colors |
| `1.20.2+` | `v1.3.0+` | data_api:function/set_color/... | Dye item based on [dye](https://minecraft.fandom.com/wiki/Dye) colors |
</details>

<details>
<summary> Set Count </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.2` | dev:set_count/`<add\|remove\|set>`_`...` | Adds, removes, or sets an [item](https://minecraft.fandom.com/wiki/Item)'s `count` nbt |
| `1.20.2+` | `v1.3.0+` | data_api:set_count/`<add\|remove\|set>`_`...` | Adds, removes, or sets an [item](https://minecraft.fandom.com/wiki/Item)'s `count` nbt |
</details>

<details>
<summary> Set Damage </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.2` | dev:set_damage/`<add\|remove\|set>`/`...` | Adds, removes, or sets an item's [damage](https://minecraft.fandom.com/wiki/Damage) nbt |
| `1.20.2+` | `v1.3.0+` | data_api:set_damage/`<add\|remove\|set>`_`...` | Adds, removes, or sets an item's [damage](https://minecraft.fandom.com/wiki/Damage) nbt |
</details>

<details>
<summary> Set Potion Color </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0+` | data_api:function/set_potion_color/... | Set an item's CustomPotionColor based on [effect](https://minecraft.fandom.com/wiki/Effect_colors/Potions_table) colors |
</details>



<br></br>
### NBT Tags

<details>
<summary> Allow in Bookshelf </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`book:1b`}} | Allows [item](https://minecraft.fandom.com/wiki/Item) to be placed in a [chiseled bookshelf](https://minecraft.fandom.com/wiki/Chiseled_Bookshelf) |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`book:true`}} | Allows [item](https://minecraft.fandom.com/wiki/Item) to be placed in a [chiseled bookshelf](https://minecraft.fandom.com/wiki/Chiseled_Bookshelf) |
</details>

<details>
<summary> Attack Entity </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`attack`:`{...}`}} | Sets an use function for any [item](https://minecraft.fandom.com/wiki/Item) type <br></br><br>Can use the following parameters:</br><br>`convert_item:{...}`, `delete:true`, `entity_data:{...}`, `function:"..."`, `hand:"<mainhand\|offhand>"`, `loot:"..."`, `max_uses:...`, `on_target:true`, `particle:"..."`, `playsound:"..."`, `predicate:"..."`, `run_command:"..."`, `summon:"..."` |

*The hand of the last [item](https://minecraft.fandom.com/wiki/Item) used to "attack" will be stored on the [scoreboard](https://minecraft.fandom.com/wiki/Scoreboard) objective: `item.HandUsed`*
</details>

<details>
<summary> Consumed Item </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`consume`:`{...}`}} | Sets a use function for any [item](https://minecraft.fandom.com/wiki/Item) type <br></br><br>Can use the following parameters:</br><br>`function:"..."`, `hand:"<mainhand\|offhand>"`, `loot:"..."`, `particle:"..."`, `playsound:"..."`, `predicate:"..."`, ``run_command:"..."`, `summon:"..."` |

*The hand of the last [item](https://minecraft.fandom.com/wiki/Item) "consumed" will be stored on the [scoreboard](https://minecraft.fandom.com/wiki/Scoreboard) objective: `item.HandUsed`*
</details>

<details>
<summary> Drop From Inventory </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.4` | `v0.2 to v1.4.1` | {data:{`inv_drop:1b`}} | The [item](https://minecraft.fandom.com/wiki/Item) falls out of the player's inventory |
| `1.20.5+` | `v0.5.0+` | {"minecraft:custom_data":{`drops_from_inventory:true`}} | The [item](https://minecraft.fandom.com/wiki/Item) falls out of the player's inventory |
</details>

<details>
<summary> † Effects </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | {data:{Effects:[{`id:"dev:preset"`, `item`:`"#ANY_VANILLA_ITEM"`}]}} | Copies the [effects](https://minecraft.fandom.com/wiki/Effect) of vanilla foods when consumed |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{Effects:[{`id:"data_api:preset"`, `item`:`"#ANY_VANILLA_ITEM"`}]}} | Copies the [effects](https://minecraft.fandom.com/wiki/Effect) of vanilla foods when consumed |
| `1.16 to 1.20.4` | `v0.0 to v1.4.1` | {data:{Effects:[{`id:"minecraft:saturation"`, `lvl`:`<1 to 255>`}]}} | Adds [saturation](https://minecraft.fandom.com/wiki/Saturation) when consumed |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:food":{...}` |
</details>

<details>
<summary> † Fireproofing </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.1` | {data:{`FireCMD`:`...`}} <br>{data:{`Fireproof:1b`}}</br> | Sets `custom_model_data` of the temporary [netherite_scrap](https://minecraft.fandom.com/wiki/Netherite_Scrap) <br>Turns into `netherite_scrap` when on fire; returns to normal in your inventory</br> |
| `1.17 to 1.20.2` | `v0.2` | {data:{`fire_cmd`:`...`}} <br>{data:{`fireproof:1b`}}</br> | Sets `custom_model_data` of the temporary `netherite_scrap` <br>Turns into [netherite_scrap](https://minecraft.fandom.com/wiki/Netherite_Scrap) when on fire; returns to normal in your inventory</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`fireproof:1b`}} | Makes [item](https://minecraft.fandom.com/wiki/Item) `invulnerable` when set on fire |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:fire_resistant":{}` |
</details>

<details>
<summary> Inventory Actions </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`tick`:`{...}`}} | Sets a use function for any [item](https://minecraft.fandom.com/wiki/Item) type <br></br><br>Can use the following parameters:</br><br>`convert_item:{...}`, `delete:true`, `entity_data:{...}`, `function:"..."`, `loot:"..."`, `max_uses:...`, `on_target:true`, `particle:"..."`, `playsound:"..."`, `predicate:"..."`, ``run_command:"..."`, `slot:...`, `summon:"..."` |
</details>

<details>
<summary> Item Entity </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.4` | `v0.2 to v1.4.1` | {data:{`delete:1b`}} | Deletes [item](https://minecraft.fandom.com/wiki/Item) when dropped or spawned in |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`copy_data`:`{...}`}} | When dropped or spawned the [item](https://minecraft.fandom.com/wiki/Item) will copy from the data provided <br></br><br>Can use the following parameters:</br><br>`{block:"", nbt:"..."}`, `{entity:"", nbt:"..."}`, `{id:"..."}`, `{loot:"..."}`, `{storage:"..."}`, `{nbt:"..."}`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`run_command`:"`...`"}} | Runs a [command](https://minecraft.fandom.com/wiki/Commands) when the [item](https://minecraft.fandom.com/wiki/Item) is dropped or spawned |
| `1.16 to 1.20.2` | `v0.2` | {`summon`:`"..."`} | Summons an [entity](https://minecraft.fandom.com/wiki/Entity) when the [item](https://minecraft.fandom.com/wiki/Item) is dropped or spawned |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`summon`:`{...}`}} | Summons an [entity](https://minecraft.fandom.com/wiki/Entity) when the [item](https://minecraft.fandom.com/wiki/Item) is dropped or spawned <br></br><br>Can use the following parameters:</br><br>`{type:"..."}`, `{nbt:"..."}`, `{position:"..."}`</br> |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`drop`:`{...}`}} | Sets a use function for any [item](https://minecraft.fandom.com/wiki/Item) type <br></br><br>Can use the following parameters:</br><br>`apply_damage:true`, `convert_item:{...}`, `delete:true`, `entity_data:{...}`, `function:"..."`, `loot:"..."`, `max_uses:...`, `on_ground:true`, `on_target:true`, `particle:"..."`, `playsound:"..."`, `predicate:"..."`, `run_command:"..."`, `summon:"..."` |
</details>

<details>
<summary> Make Compostable </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`compost`:`...`}} | Allows [item](https://minecraft.fandom.com/wiki/Item) to interact with the [composter](https://minecraft.fandom.com/wiki/Composter) <br></br><br>Can use the following parameters:</br><br>`<1-100>`, `false`, `true` |
| `1.20.5+` | `v1.5.0+` | {data:{`compost`:`...`}} | Allows [item](https://minecraft.fandom.com/wiki/Item) to interact with the [composter](https://minecraft.fandom.com/wiki/Composter) <br></br><br>Can use the following parameters:</br><br>`<1-100>`, `false`, `true` |
</details>

<details>
<summary> † Original Name </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.4` | `v0.0 to v1.4.1` | {display:{`OriginalName`:`'{"...":"..."}'`}} | If [item](https://minecraft.fandom.com/wiki/Item)'s `display` name matches this value it will not show up when placed in an [item frame](https://minecraft.fandom.com/wiki/Item_Frame) |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:item_name":"..."` |
</details>

<details>
<summary> Place on Crafter </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`craftable_on`:`["..."]`}} | Used with [block entities](https://github.com/GenMode/Minecraft/wiki/Data-API#blocks) as an option for custom recipes. <br></br><br>Can use the following parameters:</br><br>`"minecraft:anvil"`, `"minecraft:enchanting_table"`, `"minecraft:fletching_table"`, `"minecraft:smithing_table"` |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`craftable_on`:`["..."]`}} | Used with [block entities](https://github.com/GenMode/Minecraft/wiki/Data-API#blocks) as an option for custom recipes. <br></br><br>Can use the following parameters:</br><br>`"minecraft:anvil"`, `"minecraft:enchanting_table"`, `"minecraft:fletching_table"`, `"minecraft:smithing_table"` |
</details>

<details>
<summary> Prevent Equipping </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data:{`no_equip:1b`}} | Prevents [item](https://minecraft.fandom.com/wiki/Item_Frame) from being worn by [entities](https://minecraft.fandom.com/wiki/Entity) |
| `1.20.2+` | `v1.3.0+` | {data:{`prevent_equip:1b`}} | Prevents [item](https://minecraft.fandom.com/wiki/Item_Frame) from being worn by [entities](https://minecraft.fandom.com/wiki/Entity) |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`prevent_equip:true`}} | Prevents [item](https://minecraft.fandom.com/wiki/Item_Frame) from being worn by [entities](https://minecraft.fandom.com/wiki/Entity) |
</details>

<details>
<summary> Prevent Fuel Use </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data:{`no_burn:1b`}} | Prevents [item](https://minecraft.fandom.com/wiki/Item_Frame) from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`prevent_fuel:1b`}} | Prevents [item](https://minecraft.fandom.com/wiki/Item_Frame) from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`prevent_fuel:true`}} | Prevents [item](https://minecraft.fandom.com/wiki/Item_Frame) from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |
</details>

<details>
<summary> † Prevent Stacking </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`no_stack:1b`}} | Prevents an [item](https://minecraft.fandom.com/wiki/Item) from stacking with other items of the same kind |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:max_stack_size":...` |
</details>

<details>
<summary> Return Item </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | {data:{`ReturnItem`:`"..."`}} | Returns a specified [item](https://minecraft.fandom.com/wiki/Item) when consumed <br></br><br>Can use the following values:</br><br>`minecraft:bowl`, `minecraft:bucket`, `minecraft:glass_bottle`, `minecraft:stick`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`return_item`:`"..."`}} | Returns a specified [item](https://minecraft.fandom.com/wiki/Item) when consumed <br></br><br>Can use the following values:</br><br>`minecraft:bowl`, `minecraft:bucket`, `minecraft:glass_bottle`, `minecraft:stick`</br>  |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`return_item`:`{...}`}} | Returns a specified [item](https://minecraft.fandom.com/wiki/Item) when consumed, `minecraft:stick`</br> <br></br><br>Can use the following parameters:</br><br>`components:{...}`, `count:...`, `id:"..."`</br> |
</details>

<details>
<summary> Right-Click </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data:{`use`:`{...}`}} | Sets a use function for an [item](https://minecraft.fandom.com/wiki/Item) <br></br><br>Can use the following parameters:</br><br>`delete:1b`, `disable_riding:1b`, `hand:"<mainhand\|offhand>"`, `run_command:"..."` |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data":{`use`:`{...}`}} | Sets a use function for any [item](https://minecraft.fandom.com/wiki/Item) type <br></br><br>Can use the following parameters:</br><br>`apply_damage:true`,`convert_item:{...}`, `delete:true`, `disable_riding:true`, `function:"..."`, `hand:"<mainhand\|offhand>"`, `loot:"..."`, `max_uses:...`, `particle:"..."`, `playsound:"..."`, `predicate:"..."`, ``run_command:"..."`, `summon:"..."` |

*The hand of the last [item](https://minecraft.fandom.com/wiki/Item) "used" will be stored on the [scoreboard](https://minecraft.fandom.com/wiki/Scoreboard) objective: `item.HandUsed`*
</details>



<br></br>
### Objectives

<details>
<summary> Attribute </summary>

| MC Version | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.1 to v0.2` | dev.MaxHealth | Modify the max_health [attribute](https://minecraft.fandom.com/wiki/Attribute) of player. Use `/function dev:run/entities/player/attributes/max_health/recalculate` to update |
| `1.20.2+` | `v1.3.0+` | CHANGED | Has been turned into a [function](https://minecraft.fandom.com/wiki/Function) instead |
</details>

<details>
<summary> Match Brightness </summary>

| MC Version | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.20 to 1.20.2` | `v0.2` | dev.DsplLight | Set [display](https://minecraft.fandom.com/wiki/Display) entity's [light level](https://minecraft.fandom.com/wiki/Light) based on surroundings instead of location. <br>Set to `-1` to initialize</br> |
| `1.20.2+` | `v1.3.0` | match.Brightness | Set [display](https://minecraft.fandom.com/wiki/Display) entity's [light level](https://minecraft.fandom.com/wiki/Light) based on surroundings instead of location. <br>Set to `-1` to initialize</br> |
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
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:entity_properties/attributes/`...` | Checks if [entity](https://minecraft.fandom.com/wiki/Entity) has a specified [attribute](https://minecraft.fandom.com/wiki/Attribute) |
| `1.20.2+` | `v1.3.0+` | data_api:attributes/`...` | Checks if [entity](https://minecraft.fandom.com/wiki/Entity) has a specified [attribute](https://minecraft.fandom.com/wiki/Attribute) |
</details>

<details>
<summary> Effects </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:entity_properties/effects/`...` | Checks if [entity](https://minecraft.fandom.com/wiki/Entity) has specified potion [effect](https://minecraft.fandom.com/wiki/Effect) |
| `1.20.2+` | `v1.3.0+` | data_api:effects/`...` | Checks if [entity](https://minecraft.fandom.com/wiki/Entity) has specified potion [effect](https://minecraft.fandom.com/wiki/Effect) |
</details>

<details>
<summary> Flags </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.1` | dev:entity_properties/flags/`...` | Checks the specified state of an [entity](https://minecraft.fandom.com/wiki/Entity) <br></br><br>Can use the following parameters:</br> <br>`is_baby`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_sitting`, `is_sneaking` |
| `1.16 to 1.20.2` | `v0.2` | dev:entity_properties/flags/`...` | Checks the specified state of an [entity](https://minecraft.fandom.com/wiki/Entity) <br></br><br>Can use the following parameters:</br> <br>`has_been_bred`,`is_baby`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_sitting`, `is_sneaking` |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:entity_properties/flags/`...` | Checks the specified state of an [entity](https://minecraft.fandom.com/wiki/Entity) <br></br><br>Can use the following parameters:</br> <br>`has_been_bred`, `is_baby`, `is_crouching`, `is_dead`, `is_hurt`, `is_moving`, `is_on_fire`, `is_riding`, `is_sitting`, `is_sleeping`, `is_sneaking`, `is_sprinting`, `is_swimming` |,
| `1.20.5+` | `v1.5.0+` | data_api:entity_properties/flags/`...` | Checks the specified state of an [entity](https://minecraft.fandom.com/wiki/Entity) <br></br><br>Can use the following parameters:</br> <br>`has_bred`, `is_baby`, `is_crouching`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_scared`, `is_sitting`, `is_sleeping`, `is_sneaking`, `is_sprinting`, `is_swimming`, `on_fire` |
</details>

<details>
<summary> Light Level </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:location_check/light/`<is\|max\|min>`_`...` | Checks if the current location's [light](https://minecraft.fandom.com/wiki/Light) level is either a specific value, above a specific value, or below a specific value |
| `1.20.2+` | `v1.3.0+` | data_api:location_check/light/`<is\|max\|min>`_`...` | Checks if the current location's [light](https://minecraft.fandom.com/wiki/Light) level is either a specific value, above a specific value, or below a specific value |
</details>

<details>
<summary> Random Chance </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:random_chance/`...`\_of\_20 | Is `randomly` true between two values `(1 to 20)` |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:random_chance/`...`\_of\_20 | Is `randomly` true between two values `(1 to 20)` |
| `1.20.5+` | `v1.5.0+` | data_api:random_chance/`...`\_of\_100 | Is `randomly` true between two values `(1 to 100)` |
</details>



<br></br>
### Storages
<details>
<summary> Entities </summary>

| MC Version | DP Update | Name | Path | Description |
| :-: | :-: | :-: | :- | :- |
| `1.20.3+` | `v1.4.0+` | data:store | ENTITY.`"minecraft:item"`.`...` | Sets an array of functions for an [item](https://minecraft.fandom.com/wiki/Item_(entity)) entity to run under certain conditions <br></br><br>Can use the following parameters:</br><br>`loadup` |
| `1.20.3+` | `v1.4.0+` | data:store | ENTITY.`"#minecraft:item_frames"`.`...` | Sets a list of functions for an [item frame](https://minecraft.fandom.com/wiki/Item_Frame) entity to run under certain conditions <br></br><br>Can use the following parameters:</br><br>`loadup`, `glow_item_frame`, `item_frame` |
| `1.20.3+` | `v1.4.0+` | data:store | ENTITY.`"minecraft:item"`.`...` | Sets an array of functions for a [player](https://minecraft.fandom.com/wiki/Player) to run under certain conditions <br></br><br>Can use the following parameters:</br><br>`dead`, `loadup`, `revived` |
| `1.20.3+` | `v1.4.0+` | data:store | ENTITY.`"#minecraft:villagers"`.`...` | Sets an array of functions for a [villager](https://minecraft.fandom.com/wiki/Villager) to run under certain conditions <br></br><br>Can use the following parameters:</br><br>`level_up`, `loadup`, `villager`, `wandering_trader` |
</details>




<br></br>
<br></br>
# Settings & Commands

<details>
<summary> Options </summary>

| Pack Version | Command | Description | Macro Arguments |
| :-: | :- | :- | :-: | 
| `v0.0 to v0.1` | /function dev:settings | Summons `settings book` | |
| `v0.2` | /function settings:data_api | Summons `settings book` | |
| `v1.3.0+` | /function gamerule:data_api/developer_mode | Toggles `"developer mode"` | {`set`:`"<true\|false>"`} |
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
| `1.20v1.3.0` | `May-4th-2024` | **MISC:**<br>Changed namespace from `"dev"` to `"data_api"`</br> <br></br><br>**BLOCKS:**</br><br>Updated `"Block Entities"` [added: `Anvil`, `Enchanting Table`, `Chiseled Bookshelf`, `Composter`, & `Jukebox`] • Updated `Custom GUIs` (added more `command` options & removed `page` limit)</br> <br></br><br>**ENTITIES:**</br><br>Updated `Custom Mobs` (added more `modelstates`, added `custom bucket data`, removed `death` framelimit)</br> <br></br><br>**FUNCTIONS:**</br><br>Added `run/commands/attribute` • Added `run/commands/calculate`</br><br>Removed `dev:run/commands/array/...` • Removed `dev:run/commands/copy/...` • Removed `dev:run/commands/disable_connected_hoppers` • Removed `dev:run/commands/item_stop` • Removed `dev:run/commands/locate_floor` • Removed `dev:run/commands/tag_thrower` • Removed `dev:run/commands/tellraw/clear`</br><br>Renamed `dev:run/commands/remove/entity` to `"data_api:run/commands/remove_entity"` • Renamed `dev:run/commands/remove/item` to `"data_api:run/commands/remove_item"`</br><br>Updated `run/commands/drop_item`</br> <br></br><br>**ITEM MODIFIERS:**</br><br>Added `function/dye_randomly` • Added `function/set_potion_color`</br><br>Renamed `set_nbt/color/...` to `"function/set_color/..."`</br><br>Updated `set_count/...` • Updated `set_damage/...`</br> <br></br><br>**NBT TAGS:**</br><br>Added `book` • Added `compost` • Added `copy_data` • Added `craftable_on` • Added `CustomArmorColor` • Added `CustomRecordData` • Added `CustomSmeltData` • Added `no_stack` • Added `use` • Added `run_command`</br><br>Removed `FireCMD`</br><br>Renamed `dev:preset` to `"data_api:preset"` • Renamed `Durability` to `CustomDurabilityData` • Renamed `no_burn` to `"prevent_fuel"` • Renamed `no_equip` to `"prevent_equip"`</br><br>Updated `preset` added `"chorus_fruit"` • Updated `CustomDurabilityData` • Updated `{data:{Enchantments:[...]}` (`name` now modifies based on `level`) • Updated `summon` • Updated `return_item` • Updated `fireproof`</br> <br></br><br>**OBJECTIVES:**</br><br>Renamed `dev.AdvTrigger` to `"adv.Trigger"` • Renamed `dev.DsplLight` to `"match.Brightness"` • Renamed `dev.GUI` to `"gui.Page"` • Renamed `dev.GUIbutton` to `"gui.Button"` • Renamed `dev.SetLight` to `"set.Light"`</br> <br></br><br>**PREDICATES:**</br><br>Added `flags/is_crouching` • Added `flags/is_on_fire` • Added `flags/is_sleeping` • Added `flags/is_sprinting` • Added `flags/is_swimming`</br><br>Removed `location_check/block_is_lit` • Removed `location_check/in_void`</br><br>Renamed `entity_settings/attributes/...` to `"attributes/..."` • Renamed `entity_settings/effects/...` to `"effects/..."` • Renamed `entity_settings/flags/...` to `"flags/..."`</br> <br></br><br>**SETTINGS:**</br><br>Added `gamerule:data_api/developer_mode` • Removed `settings:data_api` |
| `1.20v1.3.1` | `May-8th-2024` | **MISC:**<br>Misc `bug` fixes • Misc `feedback text` changes • Transfered `assets`</br> <br></br><br>**ENTITIES:**</br><br>Added nbt tag `track_color:1b` to custom entities</br><br>Removed model tag `dead_suffocating` • Removed model tag `hurt_suffocating` • Removed model tag `suffocating`</br> |
| `1.20v1.4.0` | `May-25th-2024` | **MISC:**<br>Updated to Minecraft `1.20.3`</br> <br></br><br>**BLOCKS:**</br><br>Updated `Block Entities`: taking items now uses `left-click` instead of `right-click` • Updated `Block Entities`: taking items now uses `entity.item.pickup` sound effect instead of `block.wood.break`</br> <br></br><br>**FUNCTIONS:**</br><br>Removed `feedback_null`</br> <br></br><br>**NBT TAGS:**</br><br>Fixed bug with `CustomSmeltData` having failed `hopper outputs`</br> <br></br><br>**STORAGES:**</br><br>Added `ENTITY."minecraft:item"` • Added `ENTITY."#minecraft:item_frames"` • Added `ENTITY."minecraft:player"` • Added `ENTITY."#minecraft:villagers"` |
| `1.20v1.4.1` | `May-28th-2024` | Updated to Minecraft `1.20.4`|
</details>
<br></br>
<br></br>