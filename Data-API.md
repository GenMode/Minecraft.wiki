# About
*Welcome to the Data API wiki*
|Dev Resources|
|:-:|
|[![](https://i.imgur.com/72Cmru1.png "Title card for Data API")](https://i.imgur.com/SJ2MbW1) <br></br> <br>**Edition:** [Java Edition](https://minecraft.fandom.com/wiki/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Type:** [Datapack](https://minecraft.fandom.com/wiki/Data_pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Release Date:** June 6, 2023</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Latest Update:** [v0.2](https://modrinth.com/datapack/developer-resources/version/0.2)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Versions:**</br> <br>[1.16](https://minecraft.fandom.com/wiki/Java_Edition_1.16) - [1.20](https://minecraft.fandom.com/wiki/Java_Edition_1.20)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Dependencies:**</br> <br>n/a</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Downloads:**</br> <br>• [Modrinth](https://modrinth.com/datapack/developer-resources)</br> <br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-developer-resources/)</br>|

This datapack was made when I realized a lot of my API's features should be more accessible to the public. [Minecraft](https://minecraft.fandom.com/wiki/Minecraft) severely lacks tools for developers and with this I hope that issue will be at the very least lessened.

<br></br>
<br></br>
# Features
## Custom Development Support
<details>
<summary> Custom Durability (1.17+) [v0.2+] </summary><blockquote>

Uses nbt tags to provide a custom durability system for tools and armor. All you nned to do is set the Dbt tag and it will calculate the rest for you as you use it

    {data:{Durability:{Dbt:#}}}

</details>

<details>
<summary> Custom Enchantments (1.17+) </summary><blockquote>
This doesn't make the enchantment function for you, but many actions like repairing in an anvil will clear an enchantment from the `Enchantments:[...]` tag. With this though it'll replace it as soon as it's cleared giving it a functional persistence, as well as be able to specify the name that shows up as well

    {data:{Enchantments:[{id:"...", lvl:..., Name:'{"...":"..."}'}]}}
</details>

<details>
<summary> Custom GUIs (1.17+) [v0.2+] </summary><blockquote>

These custom GUIs use a [Barrel](https://minecraft.fandom.com/wiki/Barrel) as the inventory and a [Marker](https://minecraft.fandom.com/wiki/Marker) to store and modify the data. The result is [items](https://minecraft.fandom.com/wiki/Item) that cannot be moved or taken by players, perfect for custom features. 

<details>
<summary> How to set a GUI </summary><blockquote>

- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1664710065658511362 "Datapack Gen (Twitter)")

First you want a Barrel placed down with a Marker in the same location. You can fill the Barrel with items and then run the following command (as and at the marker) to initialize it: 

    /scoreboard players <target entity> set dev.GUI -1

From there on you can keep setting up to 9 GUIs, to switch between them just run the same command again but instead set it from 1-9 corresponding with which page is saved. You can also set it to 0 for an `"Editing..."` page to modify new GUIs to add

<br>**WARNING:** If the Marker is killed and the storage function is on there may be loss of items. To prevent this make sure to run the following command to make it drop its (non-GUI) inventory</br>

<br></br>
### Setting GUIs through `/data` command:
Adding items then running scores is easy enough, but some projects require you to have the GUI ready the moment the Marker is loaded in. Thankfully you can modify the data using the `/data modify` command


**REQUIRED:** Modify GUI items:

    /data modify entity <target entity> data.GUI[{page:<1-9>}].Items set value [{...}]
- Example: `{Slot:15b,id:"minecraft:stone",Count:48b,tag:{data:{GUI:"button"}}}`


**REQUIRED:** Modify `ItemCount` (must match number of GUI items in the page):

    /data modify entity <target entity> data.GUI[{page:<1-9>}.ItemCount set value ...

**REQUIRED:** Set page (also identifies the Marker as a GUI):

    /scoreboard players set <target entity> dev.GUI <1-9>
</details>

<details>
<summary> What are "buttons"? </summary><blockquote>

When an item with the nbt `"{tag:{data:{GUI:button}}}"` is in the GUI this will be counted as a button. As with all GUI items it cannot be grabbed but when clicked the Marker entity will gain a score on the objective `dev.GUIbutton` corresponding to the button's slot number so as to be detected for interactive purposes.
</details>

<details>
<summary> Other things you can do with GUIs </summary><blockquote>

There are various commands you can run to change how the GUI is interacted with

 Remove selected page: 

    /function dev:run/blocks/containers/gui/pages/remove/page_<1-9>
 Set GUI to return to selected page when closed:

    /function dev:run/blocks/containers/gui/pages/set_as_home/page_<1-9>

    /data modify entity <target entity> data.GUI[{page:<1-9>}.DefaultHome set value 1b
 Set page to keep items when switched:

    /function dev:run/blocks/containers/gui/pages/set_as_storage/page_<1-9>

    /data modify entity <target entity> data.GUI[{page:<1-9>}].StoreItems set value 1b 
Set to add temporary nbt to items under `{tag:{data:{OreDict:[...]}}}` to aid detection:

    /function dev:run/blocks/containers/gui/pages/set_to_convert_nbt/page_<1-9>

    /data modify entity <target entity> data.GUI[{page:<1-9>}].ConvertData set value 1b
Set to return items when GUI is closed:

    /function dev:run/blocks/containers/gui/pages/set_to_return_items/page_<1-9>

    /data modify entity <target entity> data.GUI[{page:<1-9>}.ReturnItems set value 1b
</details>
</details>

<details>
<summary> Custom Hats (1.17+) [v0.2+] </summary><blockquote>

Allows the ability to create an item that switches between two modes depending on where it is. When it is on your head its `id` and `CustomModelData` will match the details specified in the `hat_on` tag, when in your inventory they will match the `hat_off` tag instead. 

    {data:{CustomHatData:{hat_off:{id:"minecraft:...", CustomModeldata:...}}}}
    {data:{CustomHatData:{hat_on:{id:"minecraft:...", CustomModeldata:...}}}}
</details>

<details>
<summary> Custom Mobs </summary><blockquote>

<details>
<summary> Creating a Custom Mob </summary>

In order to make a custom mob you need a base [Mob](https://minecraft.fandom.com/wiki/Mob) and an [Armor Stand](https://minecraft.fandom.com/wiki/Armor_Stand). Both being invisible is preferable but not required. You must then give them both matching [scores](https://minecraft.fandom.com/wiki/Scoreboard) on the [objectives](https://minecraft.fandom.com/wiki/Scoreboard#Objectives) `dev.MobUUID` (for the base mob) and `dev.MobUUID2` (for the armor stand). This will teleport and rotate the Armor Stand to the Mob's location as well as allow it to change models based off of data. The armor stand will also die if the Mob no longer exists 
</details>

<details>
<summary> How to prevent scoreboard UUID conflicts </summary>


Sometimes when adding a scoreboard UUID it's hard to make sure it doesn't conflict with another mob. To bypass that I personally like to use the following command in my datapacks

    /execute store result score <target entity> <objective> run scoreboard players add $CountUp dev.Settings 1
What this does is add up to a dummy score each time its run then copies it to the targeted entity. Using this I've had little concern for conflicting IDs as it'll keep going up until it reaches the scoreboard max limit. 
</details>

<details>
<summary> Setting up entity models </summary>

As with most custom mobs they're based on having an item with a model applied through [CustomModelData](https://mcmodels.net/how-to-tutorials/resource-pack-tutorials/what-is-custommodeldata-2/) on the armor stand. This datapack works the same way, but it also provides an ability to automatically switch between states. It does this by reading stored data on an item in an armor stand's head. The following will list the OPTIONAL states and the corresponding data to modify

Death Animations:

    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.death[{Frame:1b}] set value {Frame:1b, id:"...", CustomModelData:...}
    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.death[{Frame:1b}] set value {Frame:2b, id:"...", CustomModelData:...}
    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.death[{Frame:1b}] set value {Frame:3b, id:"...", CustomModelData:...}
    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.death[{Frame:1b}] set value {Frame:4b, id:"...", CustomModelData:...}
Hurt Model:

    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.hurt set value {id:"...", CustomModelData:...}
Sitting Model:

    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.sitting set value {id:"...", CustomModelData:...}
Standing Model:

    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.standing set value {id:"...", CustomModelData:...}
Walking Model:

    /data modify entity <target entity> ArmorItems[3].tag.data.CustomEntityData.walking set value {id:"...", CustomModelData:...}
</details>

<details>
<summary> Misc features </summary>

- If you name a mob with a [Name Tag](https://minecraft.fandom.com/wiki/Name_Tag) the name will be displayed on the model as well
</details>
</details>
</details>

<br></br>
## Entities

### Block Entities `1.17+` `v0.2+`

Minecraft [blocks](https://minecraft.fandom.com/wiki/Block) can't be targeted in a range or have their location selected. Now when placing down some blocks a Marker will also be placed on its location as well. The Marker can be selected by its nbt data: `@e[type=minecraft:marker, nbt={data:{BlockID:"..."}}]

| DP Update | Block |
| :-: | :-: |
| v0.2+ | [#Campfires](https://minecraft.fandom.com/wiki/Campfire) |
| v0.2+ | [Cauldrons](https://minecraft.fandom.com/wiki/Cauldron)  |
| v0.2+ | [Crafting Table](https://minecraft.fandom.com/wiki/Crafting_Table) |
| v0.2+ | [Fletching Table](https://minecraft.fandom.com/wiki/Fletching_Table) |
| v0.2+ | [#Furnaces](https://minecraft.fandom.com/wiki/Furnace) |
| v0.2+ | [Smithing Table](https://minecraft.fandom.com/wiki/Smithing_Table) |

<br></br>
## Functions

<details>
<summary> [Expand] </summary>

**Array:** 
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.2+ | `/function dev:run/commands/array/cycle` | Cycles data in an array and output it to `storage dev:temp NBT.Output` (requires data in `storage dev:temp NBT.Array`) |
| 1.16+ | v0.2+ | `/function dev:run/commands/array/remove` | Removes targeted value and output it to `storage dev:temp NBT.Output` (requires data in `storage dev:temp` under `NBT.Array` & `NBT.Target`) |

**Calculate:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.20.2 | v1.3.0 | `/function dev:run/commands/calculate` {args:{`input`:`#`}} <br>`/function dev:run/commands/calculate` {args:{input:{`block`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{input:{`entity`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{input:{score:{`name`:`"..."`, `nbt`:`"..."`}}}}</br> <br>`/function dev:run/commands/calculate` {args:{input:{`storage`:`"..."`, `nbt`:`"..."`}}}</br> | sets the calculator's input (defaults to 0) |
| 1.20.2 | v1.3.0 | `/function dev:run/commands/calculate` {args:{`input2`:`#`}} <br>`/function dev:run/commands/calculate` {args:{input2:{`block`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{input2:{`entity`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{input2:{score:{`name`:`"..."`, `nbt`:`"..."`}}}}</br> <br>`/function dev:run/commands/calculate` {args:{input2:{`storage`:`"..."`, `nbt`:`"..."`}}}</br> | sets the calculator's second input (defaults to 0) |
| 1.20.2 | v1.3.0 | `/function dev:run/commands/calculate` {args:{`operation`:`"add\|subtract\|multiply\|divide\|square\|sqrt"`}} <br>`/function dev:run/commands/calculate` {args:{operation:{`block`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{operation:{`entity`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{operation:{score:{`name`:`"..."`, `nbt`:`"..."`}}}}</br> <br>`/function dev:run/commands/calculate` {args:{operation:{`storage`:`"..."`, `nbt`:`"..."`}}}</br> | sets the calculator's operation (defaults to "add") |
| 1.20.2 | v1.3.0 | `/function dev:run/commands/calculate` {args:{`output`:`feedback`}} <br>`/function dev:run/commands/calculate` {args:{output:{`block`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{output:{`entity`:`"..."`, `nbt`:`"..."`}}}</br> <br>`/function dev:run/commands/calculate` {args:{output:{score:{`name`:`"..."`, `nbt`:`"..."`}}}}</br> <br>`/function dev:run/commands/calculate` {args:{output:{`storage`:`"..."`, `nbt`:`"..."`}}}</br> | sets the calculator's output (defaults to "feedback"). Adding "feedback:1b" anywhere within `output:{...}` will run a feedback text as well |

**Disable Hoppers:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `/function dev:run/commands/disable_connected_hoppers` | Disables [hoppers](https://minecraft.fandom.com/wiki/Hopper) connected to selected location |
    
**Drop Item:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.2 only | `/function dev:run/commands/drop_item/armor.` ... <br>`/function dev:run/commands/drop_item/container.` ...</br> <br>`/function dev:run/commands/drop_item/weapon.` ...</br> | Set an item to drop at a specified slot in a player (or entity)'s inventory |
| 1.20.2+ | v1.3.0+ | `/function dev:run/commands/drop_item` {name:"`armor.`\|`container.`\|`weapon.` ...", slot:"`Slot:...b`"} | Set an item to drop at a specified slot in a player (or entity)'s inventory |
    
**Feedback Null:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `/function dev:run/commands/feedback_null` | Disable the feedback text from function (must be included in the code) |
     
**Stop Item:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `/function dev:run/commands/item_stop` | Stop moving item (run as item) |

**Tag Thrower:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `/function dev:run/commands/tag_thrower` | Tags thrower with `dev.TempThrower` to be targeted. Must be removed when done (run as item entity)  |

**Tellraw:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `/function dev:run/commands/tellraw/clear` | Wipe chat clean of messages |

**Remove:**
| MC Version | DP Update | Command | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0+ | `/function dev:run/commands/remove/entity` | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| 1.16+ | v0.3.0+ | `/function dev:run/commands/remove_entity` | Kills an entity without [loot](https://minecraft.fandom.com/wiki/Loot_table) or [particle effects](https://minecraft.fandom.com/wiki/Particles) (run as entity) |
| 1.16+ | v0.0+ | `/function dev:run/commands/remove/item` | Removes 1 from an item's `Count` |
| 1.16+ | v1.3.0+ | `/function dev:run/commands/remove_item` | Removes 1 from an item's `Count` |
</details>
</details>

<br></br>
## Items 

<details>
<summary> [Expand] </summary>

**MODIFIERS**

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
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`entity`:{`name`:`"..."`, `path`:`"..."`}}}} | When in entity form copies item from an entity's data |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`item`:`"{...}"`}}} | When in entity form copies item from stored data |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`loot_table`:`"..."`}}} | When in entity form copies item from loot table |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`nbt`:`"{...}"`}}} | When in entity form copies nbt tags from stored data |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`storage`:{`name`:`"..."`, `path`:`"..."`}}}} | When in entity form copies item from an storage's data |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`run_command`:`"..."`}}} | Runs command before data is copied over to item |
| 1.20.2+ | v1.3.0+ | {data:{copy_data:{`run_command2`:`"..."`}}} | Runs command after data is copied over to item |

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
| 1.17+ | v0.0 to v0.1 | {data:{`Fireproof:1b`}} | Turns into `netherite_scrap` when on fire; returns to normal in your inventory |
| 1.17+ | v0.2+ | {data:{`fireproof:1b`}} | Turns into `netherite_scrap` when on fire; returns to normal in your inventory |
| 1.17+ | v0.0 to v0.1 | {data:{`FireCMD`:`...`}} | Sets `custom_model_data` of the temporary `netherite_scrap` |
| 1.17+ | v0.2+ | {data:{`fire_cmd`:`...`}} | Sets `custom_model_data` of the temporary `netherite_scrap` |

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
| 1.17+ | v0.2+ | {data:{`no_burn:1b`}} | Prevents item from being used as [fuel](https://minecraft.fandom.com/wiki/Smelting#Fuel) |

**Original Name:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.17+ | v0.0+ | {display:{`OriginalName`:`'{"...":"..."}'`}} | If item's `display` name matches this value it will not show up when placed in an item frame |

**Return Item:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.0 to v0.2 | {data:{`ReturnItem`:`"minecraft:bowl"`}} <br>{data:{`ReturnItem`:`"minecraft:bucket"`}}</br> <br>{data:{`ReturnItem`:`"minecraft:glass_bottle"`}}</br> <br>{data:{`ReturnItem`:`"minecraft:stick`"}}</br> | Returns a specified item when consumed |
| 1.16+ | v1.3.0+ | {data:{`return_item`:`"minecraft:bowl"`}} <br>{data:{`return_item`:`"minecraft:bucket"`}}</br> <br>{data:{`return_item`:`"minecraft:glass_bottle"`}}</br> <br>{data:{`return_item`:`"minecraft:stick`"}}</br> | Returns a specified item when consumed |

**Summon:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.16+ | v0.2 only | {`summon`:`"..."`} | Summon an `entity` in the place of the `item` when thrown |
| 1.20.2+ | v1.3.0+ | {summon:{`copy_motion:1b`}} | Copies motion data of the item to spawned entity (optional) |
| 1.20.2+ | v1.3.0+ | {summon:{`position`:`"..."`}} | Specifies a location for the entity summoned to spawn at (optional) |
| 1.20.2+ | v1.3.0+ | {summon:{`type`:`"..."`}} | Summon any `entity` in place of the `item` when thrown |

**Use:**
| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| 1.20.2+ | v1.3.0+ | {data:{use:{`disable_riding:1b`}}} | Disables the ability to mount while holding this item (optional) |
| 1.20.2+ | v1.3.0+ | {data:{use:{`hand`:"`mainhand\|offhand`"}}} | Restricts use command to a specific hand (optional) |
| 1.20.2+ | v1.3.0+ | {data:{use:{`run_command`:`"..."`}}} | Runs a command when the item has been used |

*The hand of the last item that ran a "use" can be checked with the scoreboard: `dev.HandUsed`*


</details>
    
<br></br>
## Objectives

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
## Predicates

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

<details open>
<summary> [Collapse] </summary>

### Gamerules: `v1.3.0+`
| Pack Version | Command |
| :-: | :- |
| v1.3.0+ | `/function gamerule:data_api/developer_mode` {`set`:"<`true\|false`>"} |   

### Settings: `v0.0 to v0.2`
| Pack Version | Command |
| :-: | :- |
| v0.0 to v0.1 | `/function dev:settings` |
| v0.2 only | `/function settings:data_api` |

### Uninstall:
| Pack Version | Command |
| :-: | :- |
| v0.0 to v0.1 | `/function uninstall:developer_resources`
| v0.2+ | `/function uninstall:data_api` |

</details>
<br></br>
<br></br>

# History

<details open>
<summary> [Collapse] </summary>

| Version ID | Release Date | Information |
| :- | :- | :-: |
|1.19v0.0| Jun-6th-2023 | **MISC:**<br>Launched "Developer Resources" • Added `settings book`</br><br></br> <br>**FUNCTIONS:**</br><br>Added `disable_connected_hoppers` • Added `feedback_null` • Added `item_stop` • Added `remove/...` • Added `tag_thrower` • Added `tellraw/clear`</br><br></br> <br>**ITEM MODIFIERS:**</br><br>Added `set_count/...` • Added `set_damage/...`</br><br></br> <br>**ITEM NBT TAGS:**</br><br>Added `Duarbility` • Added `Effects` • Added `Enchantments` • Added `Fireproof` • Added `OriginalName` • Added `ReturnItem`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.SetLight`</br><br></br> <br>**PREDICATES:**</br><br>Added `effects/...` • Added `has_inventory_space` • Added `is_riding` • Added `is_sneaking` • Added `in_void` • Added `light/...` • Added `random_chance/...`</br> |
| 1.20v0.1 | Jun-12th-2023 | **MISC:**<br>Added `Custom Mob Support`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.MaxHealth`</br><br></br> <br>**PREDICATES:**</br><br>Added `is_baby` • Added `is_dead` • Added `is_hurt` • Added `is_moving` • Added `is_sitting`</br>  |
| 1.20v0.2 | Nov-8th-2023 | **MISC:**<br>Renamed to "Data API" • Moved settings command</br><br></br> <br>**BLOCKS:** Added customizable GUIs • Converted [`#campfires`, `#cauldrons`, `crafting_table`, `composter`, `fletching_table`, `#furnaces`, `smithing_table`] into targetable entities</br><br></br> <br>**FUNCTIONS:**</br><br>Added `copy/name_to_customname` • Added `copy/entity_data` • Added `copy/entity_data_from_tag` • Added `drop_item/...`</br><br></br> <br>**ITEMS & MODIFIERS:**</br><br>Added nbt tag `CustomHatData` • Added nbt tag `delete:1b` • Added nbt tag `inv_drop:1b` • Added nbt tag `no_equip:1b` • Added nbt tag `summon` • Added modifier `dev:set_nbt/display/color/...` • Renamed nbt tag `NoBurn:1b` to `no_burn:1b`</br><br></br> <br>**OBJECTIVES:**</br><br>Added `dev.DsplLight` • Removed `dev.Effect`</br><br></br> <br>**PREDICATES:**</br><br>Added `dev:location_check/is_lit` • Added `dev:entity_properties/attributes/...` • Added `dev:entity_properties/flags/has_been_bred`</br>|
| 1.20v1.3.0 | TBA | TBA |
</details>
<br></br>
<br></br>