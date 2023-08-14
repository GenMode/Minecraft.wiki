# Developer Resources 1.20 v0.1
|Dev Resources|
|:-:|
|![](https://i.imgur.com/YIka8UK.png) <br></br> <br>**Edition:** [Java Edition](https://minecraft.fandom.com/wiki/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Type:** [Datapack](https://minecraft.fandom.com/wiki/Data_pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Versions:**</br> <br>[1.16](https://minecraft.fandom.com/wiki/Java_Edition_1.16) - [1.20](https://minecraft.fandom.com/wiki/Java_Edition_1.20)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br> <br>**Downloads:**</br> <br>• [Modrinth](https://modrinth.com/datapack/developer-resources/versions)</br> <br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-developer-resources/)</br>|

This datapack was made when I realized a lot of my API's features should be more accessible to the public. Minecraft heavily lacks tools for developers and with this I hope that issue will be at the very least lessened.

<br></br>

## Features

### Custom GUI (Version 1.17+) [Coming v0.2]
These custom GUIs use a [Barrel](https://minecraft.fandom.com/wiki/Barrel) as the inventory and a [Marker](https://minecraft.fandom.com/wiki/Marker) to store and modify the data. The result is items that cannot be moved or taken by players, perfect for custom features. 

<details>
<summary> How to set a GUI </summary>

[Click here for a video demonstration](https://twitter.com/DatapackGen/status/1664710065658511362 "Datapack Gen (Twitter)")

First you want a Barrel placed down with a Marker in the same location. You can fill the Barrel with items and then run the following command (as and at the marker) to initialize it: 

    /scoreboard players @s set dev.GUI -1

From there on you can keep setting up to 9 GUIs, to switch between them just run the same command again but instead set it from 1-9 corresponding with which page is saved. You can also set it to 0 for an `"Editing..."` page to modify new GUIs to add

<br>**WARNING:** If the Marker is killed and the storage function is on there may be loss of items. To prevent this make sure to run the following command to make it drop its (non-GUI) inventory</br>

<br></br>
#### Setting GUIs through `/data` command:
Adding items then running scores is easy enough, but some projects require you to have the GUI ready the moment the Marker is loaded in. Thankfully you can modify the data using the `/data modify` command


**REQUIRED:** Modify GUI items:

    /data modify entity @s data.GUI[{page:<1-9>}].Items set value [{...}]
- Example: `{Slot:15b,id:"minecraft:stone",Count:48b,tag:{data:{GUI:"button"}}}`


**REQUIRED:** Modify `ItemCount` (must match number of GUI items in the page):

    /data modify entity @s data.GUI[{page:<1-9>}.ItemCount set value ...

**REQUIRED:** Set page (also identifies the Marker as a GUI):

    /scoreboard players set @s dev.GUI <1-9>
</details>

<details>
<summary> What are "buttons"? </summary>

When an item with the nbt `"{tag:{data:{GUI:button}}}"` is in the GUI this will be counted as a button. As with all GUI items it cannot be grabbed but when clicked the Marker entity will gain a score on the objective `dev.GUIbutton` corresponding to the button's slot number so as to be detected for interactive purposes.
</details>

<details>
<summary> Other things you can do with GUIs </summary>

There are various commands you can run to change how the GUI is interacted with

 Remove selected page: 

    /function dev:run/blocks/containers/gui/pages/remove/page_<1-9>
 Set GUI to return to selected page when closed:

    /function dev:run/blocks/containers/gui/pages/set_as_home/page_<1-9>

    /data modify entity @s data.GUI[{page:<1-9>}.DefaultHome set value 1b
 Set page to keep items when switched:

    /function dev:run/blocks/containers/gui/pages/set_as_storage/page_<1-9>

    /data modify entity @s data.GUI[{page:<1-9>}].StoreItems set value 1b 
Set to add temporary nbt to items under `{tag:{data:{OreDict:[...]}}}` to aid detection:

    /function dev:run/blocks/containers/gui/pages/set_to_convert_nbt/page_<1-9>

    /data modify entity @s data.GUI[{page:<1-9>}].ConvertData set value 1b
Set to return items when GUI is closed:

    /function dev:run/blocks/containers/gui/pages/set_to_return_items/page_<1-9>

    /data modify entity @s data.GUI[{page:<1-9>}.ReturnItems set value 1b
</details>

### Entities

#### Block Entities
Minecraft blocks can't be targeted in a range or have their location selected. Now when placing down some blocks a Marker will also be placed on its location as well. The Marker can be selected by its nbt data: `@e[type=minecraft:marker, nbt={data:{BlockID:"..."}}]