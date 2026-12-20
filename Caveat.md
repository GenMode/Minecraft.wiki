# About
*Welcome to the Caveat wiki*
| Caveat |
| :-: |
| [![](https://i.imgur.com/vZCjV6U.png "Title card for Caveat")](https://i.imgur.com/xLJJvWr.png) <br></br><br>**Edition:** [Java Edition](https://minecraft.wiki/w/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Type:** [Datapack](https://minecraft.wiki/w/Data_Pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Release Date:** `Jan 9th 2021`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Latest Update:** [v1.5.1](https://modrinth.com/datapack/FMLlwNZj/version/1.5.1)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Versions:**</br> <br>[1.17](https://minecraft.wiki/w/Java_Edition_1.17) - [26.4](https://minecraft.wiki/w/Java_Edition_26.4)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Dependencies:**</br> <br>[![](https://i.imgur.com/3Fb8NMv.png "Data API")](https://github.com/GenMode/Minecraft/wiki/Data-API)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Downloads:**</br><br>• [Curseforge](https://www.curseforge.com/minecraft/mc-mods/caveat)</br><br>• [Modrinth](https://modrinth.com/project/FMLlwNZj)</br><br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-mob-tweaks/)</br><br>• [Smithed](https://smithed.net/packs/caveat)</br> |

This adds options for better mob mechanics to the game

| Included |
| :-: |
| [![](https://i.imgur.com/1nO8jZ8.png "Reader")](https://github.com/GenMode/Minecraft/wiki/%5BCLOSED%5D-%E2%80%90-Reader) [![](https://i.imgur.com/PdLTvlF.png "Self Placing Objects (PMC)")](https://www.planetminecraft.com/data-pack/gen-s-not-just-objects-datapack/) [![](https://i.imgur.com/09gybor.png "Server Utilities (PMC)")](https://www.planetminecraft.com/data-pack/gen-s-player-commands/) [![](https://i.imgur.com/gwtniY6.png "Sheep Painter (PMC)")](https://www.planetminecraft.com/data-pack/gen-s-sheep-painter-datapack/)  |



<br></br>
<br></br>
# Features

### Developer Support

<details>
<summary> Auto Planting </summary>

| MC Version | DP Update | Storage | Path | Description | NBT Data |
| :-: | :-: | :-: | :- | :- | :- |
| `1.20.5+` | `v1.5.0+` | caveat:store | auto_planting[{`...`}] | Runs a command when the [Item](https://minecraft.wiki/w/Item_(entity)) reaches `Age: 5000s`  | {`function: "..." (optional)`, `id: "..."`, `run_command: "..." (optional)`} |
</details>

<details>
<summary> CommandBook Commands </summary>

Stores commands that can be accessed by the `command_book`

Notes:
- `function` parameter is run with player inputs numbered in sequence order `(ex. "/tell hello" -> "$say $(1)" -> "hello")` as well as player UUID `(ex. "/tell" -> "$say $(UUID)" -> "UUID")`
- if `max_inputs` value is set, empty values are passed through as `"*null"`

| MC Version | DP Update | Storage | Path | Description | NBT Data |
| :-: | :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.1.0+` | caveat:store | commands[{`...`}] | Sets command that can be accessed by the `command_book` | {`function: "..." (optional)`, `id: "..."`, `max_inputs: ... (optional)`, `perm_lvl: ... (optional)`, `run_command: "..." (optional)`} |
</details>

<details>
<summary> Fox Use Items </summary>

| MC Version | DP Update | Storage | Path | Description | NBT Data |
| :-: | :-: | :-: | :- | :- | :- |
| `1.20.5+` | `v1.5.0+` | caveat:store | fox_use_items[{`...`}] | Defines how [foxes](https://minecraft.wiki/w/Fox) use items | {action: `<"#COMMAND" \| {#/FOX_USE_ACTIONS} \| [<"#COMMAND" \| {#/FOX_USE_ACTIONS}>]>`, id: `"..."`} <br></br><br>`#FOX_USE_ACTIONS}` uses the following parameters:</br><br>`chance: ... (optional)`, `command: "..." (optional)`, `consume: <false \| true> (optional)`, `function: "..." (optional)`, `interval: ... (optional)` | Defines how [foxes](https://minecraft.wiki/w/Fox) use this item  |
</details>

<details>
<summary> Gravestone </summary>

| MC Version | DP Update | Storage | Path | Description | NBT Data |
| :-: | :-: | :-: | :- | :- | :- |
| `1.20.5+` | `v1.5.0+` | caveat:store | gravestone`{...}` | Sets the display values of gravestones  | {base: `"..."`, head: `<"..." \| {...}>`} |
</details>



<br></br>
### Blocks

<details>
<summary> Block Changes </summary>

**Interactions:**

| MC Version | DP Update | Block | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/FHksCSM.png "#Beds")](https://minecraft.wiki/w/Bed) | Beds now heal players when [sleeping](https://minecraft.wiki/w/Bed#Sleeping) through the night |
| `1.21+` | `v1.6.0+` | [![](https://i.imgur.com/gEQxZYr.png "#Campfires")](https://minecraft.wiki/w/Fire_(disambiguation)#Blocks) [![](https://i.imgur.com/PIDuItr.png "#Campfires")](https://minecraft.wiki/w/Fire_(disambiguation)#Blocks) | Become extinguished when exposed to [rain](https://minecraft.wiki/w/Rain) |
| `1.20.3+` | `v1.4.0+` | [![](https://i.imgur.com/gEQxZYr.png "#Campfires")](https://minecraft.wiki/w/Fire_(disambiguation)#Blocks) [![](https://i.imgur.com/PIDuItr.png "#Campfires")](https://minecraft.wiki/w/Fire_(disambiguation)#Blocks) | Players are given a [regeneration](https://minecraft.wiki/w/Regeneration) effect when within 3 blocks of a campfire |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/e6XB90i.png "#Chests")](https://minecraft.wiki/w/Chest_(disambiguation)) [![](https://i.imgur.com/3GW679T.png "#Chests")](https://minecraft.wiki/w/Chest_(disambiguation)) | Can be renamed using a [Name Tag](https://minecraft.wiki/w/Name_Tag) |
| ~~`1.20.5`~~, `1.21.4+` | ~~`v1.5.0`~~, `1.7.3+` | [![](https://i.imgur.com/SiWBGIF.png "#Doors")](https://minecraft.wiki/w/Door_(disambiguation)) [![](https://i.imgur.com/bVvrHnz.png "#Doors")](https://minecraft.wiki/w/Door_(disambiguation)) | If next to eachother, both doors will open/close together when [interacted](https://minecraft.wiki/w/Wooden_Door#Usage) with by a player |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/gnX00Pi.png "#Fire")](https://minecraft.wiki/w/Fire_(disambiguation)) [![](https://i.imgur.com/1IxTHFs.png "#Fire")](https://minecraft.wiki/w/Fire_(disambiguation)) | Players now get [burned](https://minecraft.wiki/w/Damage_type) when mining fires barehanded |
| `1.21+` | `v1.6.0+` | [![](https://i.imgur.com/aEqu55j.png "#Growable_In_Rain (#crops)")](https://minecraft.wiki/w/Crops) [![](https://i.imgur.com/AJTM0yT.png "#Growable_In_Rain (#grasses)")](https://minecraft.wiki/w/Grass) [![](https://i.imgur.com/9uukxbN.png "#Growable_In_Rain (#saplings)")](https://minecraft.wiki/w/Sapling) [![](https://i.imgur.com/jLaIxxH.png "#Growable_In_Rain")](https://minecraft.wiki/w/Bamboo) [![](https://i.imgur.com/yn2fLVz.png "#Growable_In_Rain")](https://minecraft.wiki/w/Fern) [![](https://i.imgur.com/upm2w7a.png "#Growable_In_Rain")](https://minecraft.wiki/w/Grass_Block) [![](https://i.imgur.com/LbPVdRN.png "#Growable_In_Rain")](https://minecraft.wiki/w/Sugar_Cane) [![](https://i.imgur.com/xSrQfo4.png "#Growable_In_Rain")](https://minecraft.wiki/w/Sweet_Berries) | Plants now grow faster when exposed to [rain](https://minecraft.wiki/w/Rain) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/3D62YRt.png "#Path_Blocks")](https://minecraft.wiki/w/Brick_(disambiguation)) [![](https://i.imgur.com/UgRZiKR.png "#Path_Blocks")](https://minecraft.wiki/w/Concrete_(disambiguation)) [![](https://i.imgur.com/bOdZl9k.png "#Path_Blocks")](https://minecraft.wiki/w/Dirt_Path) [![](https://i.imgur.com/Vf6Ct48.png "#Path_Blocks")](https://minecraft.wiki/w/Prismarine_(disambiguation)) [![](https://i.imgur.com/P7gRXdt.png "#Path_Blocks")](https://minecraft.wiki/w/Polished) [![](https://i.imgur.com/6dF7Gxw.png "#Path_Blocks")](https://minecraft.wiki/w/Smooth_Stone) [![](https://i.imgur.com/xHvILVg.png "#Path_Blocks")](https://minecraft.wiki/w/Deepslate_Tiles) | Provides a speed buff when walked on by [Players](https://minecraft.wiki/w/Player) or [Mounts](https://minecraft.wiki/w/Riding#Mounts) |
| `1.20.3+` | `v1.4.0+` | [![](https://i.imgur.com/NiEQZZt.png "#Repairable_Anvils")](https://minecraft.wiki/w/Anvil) | Can now be repaired with [Iron Blocks](https://minecraft.wiki/w/Iron), [Iron Ingots](https://minecraft.wiki/w/Iron), and [Iron Nuggets](https://minecraft.wiki/w/Iron) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/zeNUEx7.png "Stonecutter")](https://minecraft.wiki/w/Stonecutter) | Now deals damage to [mobs](https://minecraft.wiki/w/Mob) |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/bh2QKeI.png "TNT")](https://minecraft.wiki/w/TNT) | Can now be disarmed with [Shears](https://minecraft.wiki/w/Shears) |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/bh2QKeI.png "TNT")](https://minecraft.wiki/w/TNT) | A fuse [time](https://minecraft.wiki/w/TNT#Behavior) now displays above a TNT when activated |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/wO04Wjy.png "Water Cauldron")](https://minecraft.wiki/w/Cauldron) | Now deals damage [Endermen](https://minecraft.wiki/w/Enderman) |
</details>



<br></br>
### Entities

<details>
<summary> Misc Changes </summary>

| MC Version | DP Update | Entity | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.2.0+` | Any | Can be named `"Clear"` to remove its `CustomName` data |
| `1.20.2+` | `v1.0.0+` | Any | Can be named `"Silent"` to give it the `Silent: true` tag |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/F9gbzG0.png "#Displays_Name")](https://minecraft.wiki/w/Armor_Stand) [![](https://i.imgur.com/fO3w1RX.png "#Displays_Name")](https://minecraft.wiki/w/Item_(entity)) | Displays `CustomName` when spawned in |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/VqYoz88.png "#Item_Frames")](https://minecraft.wiki/w/Frame) [![](https://i.imgur.com/WSXv8HM.png "#Item_Frames")](https://minecraft.wiki/w/Frame) | Stored items [rotate](https://minecraft.wiki/w/Item_Frame#Rotation) counterclockwise when right-clicking while sneaking |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/VqYoz88.png "#Item_Frames")](https://minecraft.wiki/w/Frame) [![](https://i.imgur.com/WSXv8HM.png "#Item_Frames")](https://minecraft.wiki/w/Frame) | Using a [potion of invisibility](https://minecraft.wiki/w/Potion_of_Invisibility) on an item frame will turn it invisible |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/L0dWPUf.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/6Fw0pq4.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/h6yp60e.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/lU1fQHY.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/huKFZKn.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/sr3H6cN.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/fhw2S6i.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/Cdl7dPn.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/4v9qa5F.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/RolRIKs.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/zK4h9e8.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) | Can activate [Note Blocks](https://minecraft.wiki/w/Note_Block) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/L0dWPUf.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/6Fw0pq4.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/h6yp60e.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/lU1fQHY.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/huKFZKn.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/sr3H6cN.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/fhw2S6i.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/Cdl7dPn.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/4v9qa5F.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/RolRIKs.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) [![](https://i.imgur.com/zK4h9e8.png "#Projectiles")](https://minecraft.wiki/w/Category:Projectiles) | Can break [#Amethyst Clusters](https://minecraft.wiki/w/Amethyst_Cluster), [Cobwebs](https://minecraft.wiki/w/Cobweb), [Corals (Fans & Plants)](https://minecraft.wiki/w/Coral_(disambiguation)), [Eggs](https://minecraft.wiki/w/Egg_(disambiguation)), [Froglights](https://minecraft.wiki/w/Froglight), [Fungi](https://minecraft.wiki/w/Fungus), [Glass](https://minecraft.wiki/w/Glass_(disambiguation)), [Ice](https://minecraft.wiki/w/Ice_(disambiguation)), [Mushroom Blocks](https://minecraft.wiki/w/Mushroom_Block), [Plants](https://minecraft.wiki/w/Plant), [Sculk](https://minecraft.wiki/w/Sculk_(disambiguation)), [Sea Pickles](https://minecraft.wiki/w/Sea_Pickle), [Shroomlight](https://minecraft.wiki/w/Shroomlight), [Sponges](https://minecraft.wiki/w/Sponge), [Tripwires](https://minecraft.wiki/w/String#Redstone_component), and [Wart Blocks](https://minecraft.wiki/w/Nether_Wart_Block) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/rCXplFt.png "#Vehicles")](https://minecraft.wiki/w/Boat) [![](https://i.imgur.com/Wi0Uwhh.png "#Vehicles")](https://minecraft.wiki/w/Minecart) | Can be silenced when moving over [wool](https://minecraft.wiki/w/Wool) blocks |
| `1.21.9+` | `v1.9.0+` | [![](https://i.imgur.com/F9gbzG0.png "Armor Stand")](https://minecraft.wiki/w/Armor_Stand) | Turns into a [Mannequin](https://minecraft.wiki/w/Mannequin) when named with a Name Tag. Poses can be cycled through by `Shift`+`Left-Click`ing |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/F9gbzG0.png "Armor Stand")](https://minecraft.wiki/w/Armor_Stand) | Shows [arms](https://minecraft.wiki/w/Armor_Stand#Equipping_items) by default |
| `1.21.6+` | `v1.8.0+` | [![](https://i.imgur.com/F9gbzG0.png "Armor Stand")](https://minecraft.wiki/w/Armor_Stand) | Swaps all [equipment](https://minecraft.wiki/w/Equipment) when `Shift`+`Right-Click`ed |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/P68QWYH.png "Experience Orb")](https://minecraft.wiki/w/Experience_Orb) | Combines together when spawned next to each other |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/VqYoz88.png "Glow Item Frame")](https://www.minecraft.wiki/w/Glow_Item_Frame) | Emits [light](https://minecraft.wiki/w/Light_(block)) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/fO3w1RX.png "Item")](https://www.minecraft.wiki/w/Item_(entity)) | Items now make a sound when landing on the ground |
</details>

<details>
<summary> Mob Changes </summary>

| MC Version | DP Update | Entity | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.2.0+` | Any | Can be named `"Clear"` to remove its `CustomName` data |
| `1.20.2+` | `v1.0.0+` | Any | Can be named `"Silent"` to give it the `Silent: true` tag |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/nLq9iyZ.png "#Aquatic")](https://minecraft.wiki/w/Aquatic_(disambiguation)) [![](https://i.imgur.com/TOTJXLD.png "#Aquatic")](https://minecraft.wiki/w/Aquatic_(disambiguation)) [![](https://i.imgur.com/JkR25LS.png "#Aquatic")](https://minecraft.wiki/w/Aquatic_(disambiguation)) [![](https://i.imgur.com/dsEkauA.png "#Aquatic")](https://minecraft.wiki/w/Aquatic_(disambiguation)) [![](https://i.imgur.com/cTZ4Y69.png "#Aquatic")](https://minecraft.wiki/w/Aquatic_(disambiguation)) | Can breathe air when given [Water Breathing](https://minecraft.wiki/w/Water_Breathing) effects |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/3U4mQNL.png "#Can_Be_Saddled")](https://minecraft.wiki/w/Riding#Mounts) [![](https://i.imgur.com/A17QRny.png "#Can_Be_Saddled")](https://minecraft.wiki/w/Riding#Mounts) [![](https://i.imgur.com/cTZ4Y69.png "#Can_Be_Saddled")](https://minecraft.wiki/w/Riding#Mounts) [![](https://i.imgur.com/LN9yPIJ.png "#Can_Be_Saddled")](https://minecraft.wiki/w/Riding#Mounts) [![](https://i.imgur.com/aWP4t1t.png "#Can_Be_Saddled")](https://minecraft.wiki/w/Riding#Mounts) | Stops moving without a [passenger](https://minecraft.wiki/w/Riding#Passengers) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/cv2skga.png "#Can_Fish")](https://minecraft.wiki/w/Cat_(disambiguation)) [![](https://i.imgur.com/m14unL5.png "#Can_Fish")](https://minecraft.wiki/w/Polar_Bear) | Can [fish](https://minecraft.wiki/w/Fishing) when standing in water |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/9EbKNSL.png "#Can_Sleep")](https://minecraft.wiki/w/Lying#Mechanics) [![](https://i.imgur.com/cv2skga.png "#Can_Sleep")](https://minecraft.wiki/w/Lying#Mechanics) [![](https://i.imgur.com/wZQb8aJ.png "#Can_Sleep")](https://minecraft.wiki/w/Lying#Mechanics) [![](https://i.imgur.com/kDGgZzR.png "#Can_Sleep")](https://minecraft.wiki/w/Lying#Mechanics) | Friendly mobs now [regenerate](https://minecraft.wiki/w/Regeneration) health when sleeping |
| `1.21.6+` | `v1.8.0+` | [![](https://i.imgur.com/61I0YUG.png "#Flying_Mobs")](https://minecraft.wiki/w/Ghast_(disambiguation)) [![](https://i.imgur.com/OTknuKW.png "#Flying_Mobs")](https://minecraft.wiki/w/Ghast_(disambiguation)) | Flies faster when under the [Speed](https://minecraft.wiki/w/Speed) effect |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/cCyEs2E.png "#Has_Equipment")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/mHujhUy.png "#Has_Equipment")](https://minecraft.wiki/w/Vex) [![](https://i.imgur.com/lotLxzi.png "#Has_Equipment")](https://minecraft.wiki/w/Vindicator) [![](https://i.imgur.com/PU9NJAs.png "#Has_Equipment")](https://minecraft.wiki/w/Zombie_(disambiguation)) | Now spawns with an expanded pool of [equipment](https://minecraft.wiki/w/Equipment) |
| `1.16+` | `v0.2+` | [![](https://i.imgur.com/xdv4KxY.png "#Llamas")](https://minecraft.wiki/w/Llama_(disambiguation)) [![](https://i.imgur.com/bm1zXvM.png "#Llamas")](https://minecraft.wiki/w/Llama_(disambiguation)) | Can be controlled using a [Carrot on a Stick](https://minecraft.wiki/w/Carrot_on_a_Stick) |
| `1.20.2+` | `v1.1.0+` | [![](https://i.imgur.com/cv2skga.png "#Pets")](https://minecraft.wiki/w/Taming) [![](https://i.imgur.com/aoitcWF.png "#Pets")](https://minecraft.wiki/w/Taming) [![](https://i.imgur.com/ZJ6J5fe.png "#Pets")](https://minecraft.wiki/w/Taming) | `Right-Click`+`Sneak` with an empty `mainhand` to pet it |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/CdqJoiz.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/FmFwrRJ.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/cCyEs2E.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/83KxYCq.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/SuhGpnU.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/AXlngI0.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) | [Zombifies](https://minecraft.wiki/w/Zombie_(disambiguation)) when struck by Lightning |
| `1.21+` | `v1.6.0+` | [![](https://i.imgur.com/FmFwrRJ.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/cCyEs2E.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/SuhGpnU.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/AXlngI0.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) | Converts to [Bogged](https://minecraft.wiki/w/Bogged) when underwater in [Swamp](https://minecraft.wiki/w/Swamp) biomes |
| `1.16+` | `v0.0+` | [![](https://i.imgur.com/gdlXGyo.png "#Zombies")](https://minecraft.wiki/w/Zombie_(disambiguation)) [![](https://i.imgur.com/8aaTfgV.png "#Zombies")](https://minecraft.wiki/w/Zombie_(disambiguation)) [![](https://i.imgur.com/UhzcKyM.png "#Zombies")](https://minecraft.wiki/w/Zombie_(disambiguation)) [![](https://i.imgur.com/R0EAhtC.png "#Zombies")](https://minecraft.wiki/w/Zombie_(disambiguation))  [![](https://i.imgur.com/2aUzoCl.png "#Zombies")](https://minecraft.wiki/w/Zombie_(disambiguation)) | Can be cured using a [Golden Apple](https://minecraft.wiki/w/Golden_Apple) while under the [Weakness](https://minecraft.wiki/w/Weakness) effect |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/tbn2arP.png "Allay")](https://minecraft.wiki/w/Allay) | Converts to [Vexes](https://minecraft.wiki/w/Vex) when struck by Lightning |
| `1.16+` | `v0.0+` | [![](https://i.imgur.com/CXkO7ar.png "Endermite")](https://www.minecraft.wiki/w/Endermite) | Becomes a [Shulker](https://www.minecraft.wiki/w/Shulker) when burrowing into [Purpur Blocks](https://minecraft.wiki/w/Purpur_Block) <br></br><br>Note:</br><br>- Only works if `mob_griefing` gamerule is set to `true`</br> |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/wZQb8aJ.png "Fox")](https://www.minecraft.wiki/w/Fox) | Can now use the following items: <br>[![](https://i.imgur.com/Yih4RPq.png "#Activates_Redstone: plays Note Blocks and toggles Copper Bulbs [v1.2.0+]")](https://minecraft.wiki/w/Redstone) [![](https://i.imgur.com/F0n41YN.png "#Axes: strips Logs and Wood [v1.2.0+]")](https://minecraft.wiki/w/Axe) [![](https://i.imgur.com/yduHKW8.png "#Compostable: composts items in the Composter [v1.3.0+]")](https://minecraft.wiki/w/Composter#Composting) [![](https://i.imgur.com/bYQ7A1R.png "#Hoes: tills dirt")](https://minecraft.wiki/w/Hoe) [![](https://i.imgur.com/A5xkKKJ.png "#Igniters: lights Cakes, Candles, and Campfires [v1.2.0+]")](https://minecraft.wiki/w/Flint_and_Steel) [![](https://i.imgur.com/GeCi04D.png "#Plantable: plants items on ground")](https://minecraft.wiki/w/Crops) [![](https://i.imgur.com/NQLZJiI.png "#Shovel: flattens dirt into paths")](https://minecraft.wiki/w/Shovel) [![](https://i.imgur.com/UqBhOIY.png "Bell: plays sound")](https://minecraft.wiki/w/Bell) [![](https://i.imgur.com/PctTN9H.png "Brush: brushes suspicious gravel and sand")](https://minecraft.wiki/w/Brush) [![](https://i.imgur.com/ED6eFLs.png "Carrot on a Stick: mounts nearby rideable mobs")](https://minecraft.wiki/w/Carrot_on_a_Stick) [![](https://i.imgur.com/3XsHbDV.png "Ender Pearl: teleports randomly")](https://minecraft.wiki/w/Ender_Pearl) [![](https://i.imgur.com/sr3H6cN.png "Firework Rocket: deploys fireworks [v1.6.0+]")](https://minecraft.wiki/w/Firework_Rocket) [![](https://i.imgur.com/3EGN6EK.png "Fishing Rod: fishes up loot when in water")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/6J4Offc.png "Goat Horn: plays sound")](https://minecraft.wiki/w/Goat_Horn) [![](https://i.imgur.com/8mtBi8H.png "Lead: leashes itself to fences or other mobs")](https://minecraft.wiki/w/Lead) [![](https://i.imgur.com/lYdD6mD.png "Saddle: saddles rideable mobs")](https://minecraft.wiki/w/Saddle) [![](https://i.imgur.com/93FjnvM.png "Shears: breaks tripwires and shears sheep [v1.2.0+]")](https://minecraft.wiki/w/Shear) [![](https://i.imgur.com/SZHHkyO.png "Spyglass: stops and uses it periodically [v1.2.0+]")](https://minecraft.wiki/w/Spyglass) [![](https://i.imgur.com/4tr3pPy.png "Warped Fungus on a Stick: mounts nearby Striders")](https://minecraft.wiki/w/Wapred_Fungus_on_a_Stick) [![](https://i.imgur.com/NR2Mu6t.png "Water Bucket: buckets aquatic mobs [v1.2.0+]")](https://minecraft.wiki/w/Water_Bucket)</br> <br></br><br>Note:</br><br>- Some items can only be used if `mob_griefing` gamerule is set to `true`</br> |
| `1.17+` | `v0.6+` | [![](https://i.imgur.com/VcoeLek.png "Glow Squid")](https://www.minecraft.wiki/w/Glow_Squid) | Emits [light](https://minecraft.wiki/w/Light_(block)) when not hurt |
| `1.16+` | `v0.1+` | [![](https://i.imgur.com/RVbZZHm.png "Guardian")](https://www.minecraft.wiki/w/Guardian) | Can convert into an [Elder Guardian](https://minecraft.wiki/w/Elder_Guardian) using a [Heart of the Sea](https://minecraft.wiki/w/Heart_of_the_Sea) while under the [Weakness](https://minecraft.wiki/w/Weakness) effect |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/fuWFtoA.png "Magma Cube")](https://minecraft.wiki/w/Magma_Cube) | Grows in size when fed [Magma Cream](https://minecraft.wiki/w/Magma_Cream) |
| `1.20.2+` | `v1.1.0+` | [![](https://i.imgur.com/qEL7YHP.png "Sheep")](https://www.minecraft.wiki/w/Sheep) | Can be named `"Paint"` to convert dyeable blocks beneath it to match the color it was dyed to <br></br><br>Note:</br><br>- Only works if `mob_griefing` gamerule is set to `true`</br> |
| `1.16+` | `v0.0+` | [![](https://i.imgur.com/ZeZSpS4.png "Shulker")](https://www.minecraft.wiki/w/Shulker) | Can be [dyed](https://minecraft.wiki/w/Dye). Dye can be reverted using a [Water Bucket](https://minecraft.wiki/w/Water_Bucket) or [Water Potion](https://minecraft.wiki/w/Water_Bottle) |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/VRtnefa.png "Slime")](https://minecraft.wiki/w/Slime) | Grows in size when fed [Slime Ball](https://minecraft.wiki/w/Slime_Ball) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/mXrJXlZ.png "Snow Golem")](https://minecraft.wiki/w/Snow_Golem) | Can now be healed using [Snow](https://minecraft.wiki/w/Snow_(disambiguation)#Blocks) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/mXrJXlZ.png "Snow Golem")](https://minecraft.wiki/w/Snow_Golem) | Can now have their [Pumpkin](https://minecraft.wiki/w/Carved_Pumpkin) replaced |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/kDGgZzR.png "Villager")](https://www.minecraft.wiki/w/Villager) | Can now mount [rideable](https://minecraft.wiki/w/Riding#Mounts) mobs |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/kDGgZzR.png "Villager")](https://www.minecraft.wiki/w/Villager) | Now converts to more [illager](https://minecraft.wiki/w/Illager) types when struck by lightning (not just [witches](https://minecraft.wiki/w/Witch#Spawning) anymore) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/FUAA2yx.png "Wandering Trader")](https://www.minecraft.wiki/w/Wandering_Trader) | A notification is now sent to all nearby [players](https://www.minecraft.wiki/w/Player) when the Wandering Trader arrives |
</details>

<details>
<summary> Mob Spawning </summary>

| MC Version | DP Update | Entity | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/qVzhyzp.png "#Hoglin Jockey")](https://minecraft.wiki/w/Hoglin_Jockey) | Can now spawn as an adult |
| `1.16+` | `v0.1+` | [![](https://i.imgur.com/QOMtI4m.png "Blaze")](https://minecraft.wiki/w/Blaze) | Has a 2% chance to spawn in [The Nether](https://minecraft.wiki/w/The_Nether) |
| `1.21+` | `v1.6.0+` | [![](https://i.imgur.com/DSIWaV0.png "Breeze")](https://minecraft.wiki/w/Breeze) | Has a 2% chance to spawn above `Y=128` in [The Overworld](https://minecraft.wiki/w/The_Overworld) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/fJ2dvu5.png "Cave Spider")](https://minecraft.wiki/w/Cave_Spider) | Has a 20% chance to spawn in between `y=0` and `y=50`, and a 50% chance to spawn in below `y=0` in place of regular [Spiders](https://minecraft.wiki/w/Spider) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/fcIHdq0.png "Creeper")](https://minecraft.wiki/w/Creeper) | Has a 1% chance of spawning [charged](https://minecraft.wiki/w/Creeper#Charged) |
| `1.16+` | `v0.1+` | [![](https://i.imgur.com/CXkO7ar.png "Endermite")](https://www.minecraft.wiki/w/Endermite) | Has a 7% chance to spawn when an [Enderman](https://minecraft.wiki/w/Enderman) is killed |
| `1.16+` | `v0.1+` | [![](https://i.imgur.com/RVbZZHm.png "Guardian")](https://www.minecraft.wiki/w/Guardian) | Has a 1% chance to spawn in [Ocean](https://minecraft.wiki/w/Ocean) biomes |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/g4OvpoE.png "Phantom")](https://minecraft.wiki/w/Phantom) | Has a 0.1% chance of spawning as a boss variant. Health: 60.0f |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/g4OvpoE.png "Phantom")](https://minecraft.wiki/w/Phantom) | Spawns alongside [Boss Phantoms](https://github.com/GenMode/Minecraft/wiki/Caveat#entities) as a large variant. Health: 30.0f |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/WGQ3nbd.png "Rabbit")](https://minecraft.wiki/w/Rabbit) | Has a 0.1% chance of spawning as a [Killer Bunny](https://minecraft.wiki/w/Rabbit#The_Killer_Bunny) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/mXrJXlZ.png "Snow Golem")](https://minecraft.wiki/w/Snow_Golem) | Has a 1% chance of spawning in [Snowy](https://minecraft.wiki/w/Snowy_Plains) biomes |
| `1.20.3+` | `v1.4.0+` | [![](https://i.imgur.com/SuhGpnU.png "Stray")](https://minecraft.wiki/w/Stray) | Spawns when a [Skeleton](https://minecraft.wiki/w/Skeleton_(disambiguation)) dies from [Freezing](https://minecraft.wiki/w/Damage#Freezing) damage |
| `1.16+` | `v0.1+` | [![](https://i.imgur.com/AXlngI0.png "Wither Skeleton")](https://minecraft.wiki/w/Wither_Skeleton) | Has a 10% chance to spawn in [The Nether](https://minecraft.wiki/w/The_Nether) |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/AXlngI0.png "Wither Skeleton")](https://minecraft.wiki/w/Wither_Skeleton) | Spawns when a [Skeleton](https://minecraft.wiki/w/Skeleton_(disambiguation)) dies while under the [Weakness](https://minecraft.wiki/w/Weakness) effect |
</details>

<details>
<summary> Mob Drops </summary>

| MC Version | DP Update | Mob Type | Drops | Modified Drops | Removed Drops
| :-: | :-: | :-: | :-: | :-: | :-: |
| `1.20.2 to 1.20.5` | `v1.0.0 to v1.5.2` | [![](https://i.imgur.com/8zpRqNN.png "Bee")](https://minecraft.wiki/w/Bee) | | [![](https://i.imgur.com/6h5d1HF.png "Honeycomb (chance: 1%)")](https://minecraft.wiki/w/Honeycomb) | |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/g4OvpoE.png "Boss Phantom")](https://github.com/GenMode/Minecraft/wiki/Caveat#entities) | [![](https://i.imgur.com/1bVpKSt.png "Elytra (chance: 20%)")](https://minecraft.wiki/w/Elytra)[![](https://i.imgur.com/0we974Q.png "Phantom Membrane (chance: 80%, count: 8 to 24)")](https://minecraft.wiki/w/Phantom_Membrane) | | |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/fcIHdq0.png "Creeper")](https://minecraft.wiki/w/Creeper) | | [![](https://i.imgur.com/ivXPpST.png "Music Disc (if killed by Skeleton in an Ancient City)")](https://minecraft.wiki/w/Music_Disc_5)[![](https://i.imgur.com/FiXvcAP.png "Music Disc (if killed by Skeleton in a Trial Chamber)")](https://minecraft.wiki/w/Music_Disc_Creator)[![](https://i.imgur.com/Bkga3Wt.png "Music Disc (if killed by Skeleton in a Trial Chamber)")](https://minecraft.wiki/w/Music_Disc_Creator_Music_Box)[![](https://i.imgur.com/0DxhRji.png "Music Disc (if killed by Skeleton in a Stronghold)")](https://minecraft.wiki/w/Music_Disc_Otherside)[![](https://i.imgur.com/VweAMrT.png "Music Disc (if killed by Skeleton in a Bastion Remnant)")](https://minecraft.wiki/w/Music_Disc_Pigstep)[![](https://i.imgur.com/KpoN7Jw.png "Music Disc (if killed by Skeleton in a Trial Chamber)")](https://minecraft.wiki/w/Music_Disc_Precipice)[![](https://i.imgur.com/uHtLK9k.png "Music Disc (if killed by Skeleton in a Trial Ruin)")](https://minecraft.wiki/w/Music_Disc_Relic) | |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/GUnpt1O.png "Drowned")](https://minecraft.wiki/w/Drowned) | | [![](https://i.imgur.com/80TcELQ.png "Sea Pickle (chance: 5.5%)")](https://minecraft.wiki/w/Sea_Pickle) | |
| `1.20.2 to 1.20.5` | `v1.0.0 to v1.5.2` | [![](https://i.imgur.com/CXkO7ar.png "Endermite")](https://www.minecraft.wiki/w/Endermite) | | [![](https://i.imgur.com/FDOtLr5.png "Chorus Flower (count: 0 - 1)")](https://minecraft.wiki/w/Chorus_Flower)[![](https://i.imgur.com/h5wBFFQ.png "Chorus Fruit (count: 0 - 1, weight: 5)")](https://minecraft.wiki/w/Chorus_Fruit)[![](https://i.imgur.com/3XsHbDV.png "Ender Pearl (count: 0 - 1, weight: 10)")](https://minecraft.wiki/w/Ender_Pearl) | |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/Kx4JebQ.png "Husk")](https://minecraft.wiki/w/Husk) | | [![](https://i.imgur.com/Ec9sDAC.png "Gold Ingot (chance: 8.33%)")](https://minecraft.wiki/w/Gold_Ingot) | [![](https://i.imgur.com/LH8FKGG.png "Iron Ingot")](https://minecraft.wiki/w/Iron_Ingot) |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/g4OvpoE.png "Large Phantom")](https://github.com/GenMode/Minecraft/wiki/Caveat#entities) | [![](https://i.imgur.com/0we974Q.png "Phantom Membrane (chance: 80%, count: 1 to 8)")](https://minecraft.wiki/w/Phantom_Membrane) | | |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/wyAq3Jw.png "Player")](https://minecraft.wiki/w/Player) | | [![](https://i.imgur.com/iHV61qX.png "Player Head (killed by charged Creeper)")](https://minecraft.wiki/w/Player_Head) | |
| `1.20.2 1.20.5` | `v1.2.0 to v1.5.2` | [![](https://i.imgur.com/ZeZSpS4.png "Shulker")](https://minecraft.wiki/w/Shulker) | | [![](https://i.imgur.com/02h8rpC.png "Shulker Box (killed by lighning)")](https://minecraft.wiki/w/Shulker_Box) [![](https://i.imgur.com/5VXxvfc.png "Shulker Shell (count: 0 to 2)")](https://minecraft.wiki/w/Shulker_Shell) | |
| `1.20.2 to 1.20.5` | `v1.2.0 to v1.5.2` | [![](https://i.imgur.com/hLKvngt.png "Silverfish")](https://minecraft.wiki/w/Silverfish) | | [![](https://i.imgur.com/8o84T9T.png "Iron Nugget (chance: 1%)")](https://minecraft.wiki/w/Iron_Nugget) | |
</details>

<details>
<summary> Player Changes </summary>

| MC Version | DP Update | Feature | Description | On By Default? |
| :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.3.0+` | end_return | Players are teleported to spawn when falling below `Y=-60` in `the_end` dimension | Yes |
| `1.20.5+` | `v1.5.0+` | gravestones | A `gravestone` holding a player's items is placed at their death point. The owner of the gravestone can retrieve it at any time. Any player can retrieve the gravestone once a grace period of `5min` is over.  <br></br><br>Note:</br><br>- Does not work if `keep_inventory` gamerule is set to `true`</br> | Yes |
| `1.20.2+` | `v1.2.0+` | low_health_indicator | Plays a heartbeat sound when the player reaches `6.0f` health or below | Yes |
| `1.20.2+` | `v1.1.0+` | player backup | Backs up player data every 5min storing up to 3 saves at a time. If player data is missing will reboot to most recent save. <br></br><br>Note:</br><br>- You can use the command `/function caveat:command/reclaim_data {index: ...}` to manually revert to a save</br> | Yes |
| `1.20.2+` | `v1.1.0+` | perfect_spawn | Player spawns at the exact `worldspawn` if bed is not obstructed | Yes |
| `1.20.5+` | `v1.5.0+` | reader | Displays blocks and entities you're facing. (see: [[CLOSED] - Reader](https://github.com/GenMode/Minecraft/wiki/%5BCLOSED%5D-%E2%80%90-Reader)) | No |
| `1.20.2+` | `v1.2.0+` | soft_hardcore | Sets the player in spectator mode when they die | No |
| `1.20.2+` | `v1.1.0+` | stater kit | Any item data set in the `caveat:store kits[{id: "starter"}].items[{...}]` storage path will be given to the player upon first loadup | No (empty) |
| `1.20.2+` | `v1.2.0+` | universal_sit | Players can enter the sitting animation anywhere by sneaking twice in quick succession | Yes |
| `1.20.2+` | `v1.1.0+` | visible_health | A number value representing a player's health is displayed `below_name` | Yes |
</details>

<details>
<summary> Safe Explosions </summary>

Explosions will do damage to players but won't break blocks

Notes:
- Added in Caveat `1.3.0+`
- Set to `1/true` by default

| Level | Affected Blocks/Entities |
| :- | :-: |
| 0 | |
| 1 | [![](https://i.imgur.com/fcIHdq0.png "Creeper")](https://minecraft.wiki/w/Creeper) [![](https://i.imgur.com/huKFZKn.png "Fireball")](https://minecraft.wiki/w/Fireball) |
| 2 | [![](https://i.imgur.com/fcIHdq0.png "Creeper")](https://minecraft.wiki/w/Creeper) [![](https://i.imgur.com/bh2QKeI.png "TNT")](https://minecraft.wiki/w/TNT) [![](https://i.imgur.com/huKFZKn.png "Fireball")](https://minecraft.wiki/w/Fireball)  |
</details>



<br></br>
### Items

<details>
<summary> Command Book </summary>

Players spawn in with a writable book called a "Command Book". This book provides several commands for the player to run. If you ever lose it just `sneak` while looking directly up and a new one will be provided to you

Note:
- This feature is set to `false` by default. To enable it run the command `/function gamerule:caveat/command_book {set: true}`

**Commands:**

| MC Version | DP Update | Id | Description | Syntax | Perm Lvl | Aliases |
| :-: | :-: | :- | :- | :- | :-: | :- |
| `1.20.2+` | `v1.1.0+` | backpoint | Teleports the player to their last location | `/backpoint` | 0 | `/back` |
| `1.20.2+` | `v1.1.0+` | delhome | Deletes a home specified by the player | `/delhome [<home>]` | 0 | `/dh` |
| `1.20.2+` | `v1.1.0+` | delwarp | Deletes a warp specified by the player | `/delwarp <warp>` | 2 | `/dw` |
| `1.20.2+` | `v1.1.0+` | feed | Sets a player's hunger bar to full | `/feed` | 2 | `/feed` | |
| `1.20.2+` | `v1.1.0+` | heal | Sets a player to full health | `/heal` | 2 | `/heal` | |
| `1.20.2+` | `v1.1.0+` | help | Lists available commands | `/help [<command>]` | 0 | `/?` |
| `1.20.2+` | `v1.1.0+` | home | Teleports a player to their home | `/home [<home>]` | 0 | `/h` |
| `1.20.2+` | `v1.1.0+` | invisible | Toggles a player's visibility | `/invisible` | 2 | `/i`, `/invis` |
| `1.20.2+` | `v1.1.0+` | kit | Gives player items from a kit set in the [caveat:store kits[...]](https://github.com/GenMode/Minecraft/wiki/Caveat#storages) storage `(has cooldown)` | `/kit <kit>` | 0 | `/k` |
| `1.20.2+` | `v1.1.0+` | list | Lists info for the player to see | `/list [(homes \| kits \| lists \| players \| warps)]` | 0 | `/l` |
| `1.20.2+` | `v1.3.0+` | nickname | Changes player display name when using the `command_book` chat feature | `/nickname [<name>] [<color>]` | 2 | `/nick` |
| `1.20.2+` | `v1.1.0+` | randomteleport | Teleports a player to a random location far away `(has cooldown)` | `/randomteleport` | 0 | `/rtp` |
| `1.20.2+` | `v1.1.0+` | sethome | Sets a player's home to teleport to | `/sethome [<home>]` | 0 | `/sh` |
| `1.20.2+` | `v1.1.0+` | setwarp | Sets a warp for players to teleport to | `/setwarp <warp>` | 2 | `/sw` |
| `1.20.2+` | `v1.1.0+` | spawn | Teleports a player to the worldspawn | `/spawn` | 0 | `/hub` |
| `1.20.2+` | `v1.1.0+` | tpa | Sends a teleport request to a player | `/tpa <player>` | 0 | |
| `1.20.2+` | `v1.1.0+` | tpaccept | Accepts an incoming teleport request | `/tpaccept [<player>]` | 0 | |
| `1.20.2+` | `v1.1.0+` | tpdeny | Rejects an incoming teleport request | `/tpdeny [<player>]` | 0 | `/tpreject` |
| `1.20.2+` | `v1.1.0+` | tpahere | Sends a request for a player to teleport to your location | `/tpahere <player>` | 0 | |
| `1.20.2+` | `v1.1.0+` | warp | Teleports a player to a warp | `/warp <warp>` | 0 | `/w` |
</details>

<details>
<summary> Item Changes </summary>

| MC Version | DP Update | Item | Description |
| :-: | :-: | :-: | :- |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/lPO8H4c.png "#Activates_Redstone")](https://minecraft.wiki/w/Redstone#Minecraft) [![](https://i.imgur.com/bKqPlc1.png "#Activates_Redstone")](https://minecraft.wiki/w/Redstone#Minecraft) | Activates [Copper Bulbs](https://minecraft.wiki/w/), [Note Blocks](https://minecraft.wiki/w/Note_Block), and [TNT](https://minecraft.wiki/w/TNT) when interacted with |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/tFHqdV9.png "#Compasses")](https://minecraft.wiki/w/Compass_(disambiguation)) [![](https://i.imgur.com/H1Y2UtF.png "#Compasses")](https://minecraft.wiki/w/Compass_(disambiguation)) | Displays the player's [direction](https://minecraft.wiki/w/Rotation) and [coordinates](https://minecraft.wiki/w/Coordinates) when held |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/JXR42ub.png "#Fireproof_Armor")](https://www.minecraft.wiki/w/Netherite_Armor)[![](https://i.imgur.com/nUaWEWZ.png "#Fireproof_Armor")](https://www.minecraft.wiki/w/Netherite_Armor)[![](https://i.imgur.com/5qZpIJ1.png "#Fireproof_Armor")](https://www.minecraft.wiki/w/Netherite_Armor)[![](https://i.imgur.com/tjaYv73.png "#Fireproof_Armor")](https://www.minecraft.wiki/w/Netherite_Horse_Armor)[![](https://i.imgur.com/g2d0KE2.png "#Fireproof_Armor")](https://www.minecraft.wiki/w/Netherite_Armor)[![](https://i.imgur.com/ZOiVBEj.png "#Fireproof_Armor")](https://www.minecraft.wiki/w/Netherite_Nautilus_Armor) | Gives [Fire Resistance](https://minecraft.wiki/w/Fire_Resistance) for 10 seconds when standing on a burning block while wearing a full set of [fireproof](https://minecraft.wiki/w/Data_component_format#damage_resistant) armor |
| `1.21.2+` | `v1.7.0+` | [![](https://i.imgur.com/Jlj5nWM.png "#Leather_Armor")](ttps://www.minecraft.wiki/w/Leather_Armor) [![](https://i.imgur.com/8VXH71I.png "#Leather_Armor")](ttps://www.minecraft.wiki/w/Leather_Armor) [![](https://i.imgur.com/JCbOpxQ.png "#Leather_Armor")](ttps://www.minecraft.wiki/w/Leather_Armor) [![](https://i.imgur.com/eNaC3bd.png "#Leather_Armor")](ttps://www.minecraft.wiki/w/Netherite_Horse_Armor)) [![](https://i.imgur.com/dz9kjSn.png "#Leather_Armor")](ttps://www.minecraft.wiki/w/Leather_Armor) | Turns invisible when the [Invisibility](https://minecraft.wiki/w/Invisibility) effect is applied |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/ImwgENT.png "#Light_Emitting")](https://www.minecraft.wiki/w/Item_(entity)) | [Light Emitting](https://minecraft.wiki/w/Category:Light_sources) items now emit [light](https://minecraft.wiki/w/Light_(block)) when held or thrown |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/gbGgksm.png "#Maps")](https://minecraft.wiki/w/Map) [![](https://i.imgur.com/GTQVvM8.png "#Maps")](https://minecraft.wiki/w/Map) | Displays [biome](https://minecraft.wiki/w/Biome), [coordinates](https://minecraft.wiki/w/Coordinates), and [weather](https://minecraft.wiki/w/Weather) when held |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/VKybpwe.png "#Plantable (#berries)")](https://minecraft.wiki/w/Glow_Berries) [![](https://i.imgur.com/JLZywam.png "#Plantable (#corals)")](https://minecraft.wiki/w/Coral_(disambiguation)) [![](https://i.imgur.com/WBd9rOk.png "#Plantable (#crops)")](https://minecraft.wiki/w/Crops) [![](https://i.imgur.com/b5BreTr.png "#Plantable (#dripleaves)")](https://minecraft.wiki/w/Vegetation#Cave) [![](https://i.imgur.com/GeCi04D.png "#Plantable (#flowers)")](https://minecraft.wiki/w/Flower) [![](https://i.imgur.com/AdNTK4Q.png "#Plantable (#mushrooms_and_fungi)[v1.6.0+]")](https://minecraft.wiki/w/Mushroom) [![](https://i.imgur.com/rkFHLpT.png "#Plantable (#saplings)")](https://minecraft.wiki/w/Sapling) [![](https://i.imgur.com/jLaIxxH.png "#Plantable")](https://minecraft.wiki/w/Bamboo) [![](https://i.imgur.com/tvwaXRl.png "#Plantable")](https://minecraft.wiki/w/Cactus) [![](https://i.imgur.com/nn7SX87.png "#Plantable")](https://minecraft.wiki/w/Cocoa_Beans) [![](https://i.imgur.com/55NozKK.png "#Plantable")](https://minecraft.wiki/w/Frogspawn) [![](https://i.imgur.com/qizTpAQ.png "#Plantable")](https://minecraft.wiki/w/Kelp) [![](https://i.imgur.com/YXt7eiq.png "#Plantable")](https://minecraft.wiki/w/Lily_Pad) [![](https://i.imgur.com/8YBYIEX.png "#Plantable")](https://minecraft.wiki/w/Nether_Wart) [![](https://i.imgur.com/hLNURfh.png "#Plantable")](https://minecraft.wiki/w/Sea_Pickle) [![](https://i.imgur.com/bK8hvYi.png "Sugar Cane")](https://minecraft.wiki/w/Sugar_Cane) | [Plantable](https://minecraft.wiki/w/Crops) items now place themselves instead of despawning |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/zA5zlh7.png "#Water_Potions")](https://www.minecraft.wiki/w/Water_Bottle)[![](https://i.imgur.com/4qO4xMe.png "#Water_Potions")](https://www.minecraft.wiki/w/Water_Bottle) | Cools [Lava](https://minecraft.wiki/w/Lava), fills [Cauldrons](https://minecraft.wiki/w/Cauldron), hardens [Concrete](https://minecraft.wiki/w/Concrete) and [Powder Snow](https://minecraft.wiki/w/Powder_Snow) (into [Ice](https://minecraft.wiki/w/Ice)), hydrates [Dried Ghasts](https://minecraft.wiki/w/Dried_Ghast), and wets [Dirt](https://minecraft.wiki/w/Dirt) |
| `1.20.2+` | `v1.3.0+` | [![](https://i.imgur.com/e1Fjgmo.png "Clock")](https://minecraft.wiki/w/Clock) | Displays [time](https://minecraft.wiki/w/Daylight_cycle) and [daycount](https://minecraft.wiki/w/Daylight_cycle#Moon_phases) when held |
| `1.20.2+` | `v1.2.0+` | [![](https://i.imgur.com/3XsHbDV.png "Ender Pearl")](https://minecraft.wiki/w/Ender_Pearl) | When a [mob](https://minecraft.wiki/w/Mob) is hit by an ender pearl the thrower and the mob swap places with eachother |
| `1.16+` | `v0.1+` | [![](https://i.imgur.com/0mpv93O.png "Glass Bottle")](https://www.minecraft.wiki/w/Glass_Bottle) | Can be used on an [Area Effect Cloud](https://minecraft.wiki/w/Lingering_Potion#Creating_area_effect_clouds) to reclaim it as a [Potion](https://minecraft.wiki/w/Potion) |
| `1.20.2 to 1.20.5` | `v1.0.0 to v1.5.0` | [![](https://i.imgur.com/fyyZMba.png "Golden Carrot")](https://www.minecraft.wiki/w/Golden_Carrot) | Gives [Night Vision](https://minecraft.wiki/w/Night_Vision) for 5 seconds when consumed |
| `26.1+` | `v1.10.0+` | [![](https://i.imgur.com/mP7iKLW.png "Golden Dandelion")](https://www.minecraft.wiki/w/Golden_Dandelion) | Displays particles over [AgeLocked](https://minecraft.wiki/w/Golden_Dandelion#Baby_mobs) mobs |
</details>

<details>
<summary> World Crafting </summary>

Some Items convert into other items when thrown into [Nether Portals](https://minecraft.wiki/w/Nether_Portal_(block)), [Powder Snow](https://minecraft.wiki/w/Snow_(disambiguation)), or [Water](https://minecraft.wiki/w/Water_(disambiguation))

Notes:
- toggled by `/function gamerule:caveat/misc_ai {set: "<false \| true>"}`

| MC Version | DP Update | Item | Output | Environment |
| :-: | :-: | :-: | :-: | :- |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/gEQxZYr.png "#Campfires (Lit)")](https://minecraft.wiki/w/Fire_(disambiguation)#Blocks) [![](https://i.imgur.com/PIDuItr.png "#Campfires (Lit)")](https://minecraft.wiki/w/Fire_(disambiguation)#Blocks) | [![](https://i.imgur.com/kS06tpk.png "Campfire (Off)")](https://minecraft.wiki/w/Campfire_(disambiguation)) | [Water](https://minecraft.wiki/w/Water_(disambiguation)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/Z4FyJI3.png "#Concrete_Powder")](https://minecraft.wiki/w/Concrete_Powder) | [![](https://i.imgur.com/YjgUdJJ.png "#Concrete")](https://minecraft.wiki/w/) | [Water](https://minecraft.wiki/w/Water_(disambiguation)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/gcBfCfl.png "#Convertable_to_Mud")](https://minecraft.wiki/w/Dirt_(disambiguation)) [![](https://i.imgur.com/TUWlVy7.png "#Convertable_to_Mud")](https://minecraft.wiki/w/Dirt_(disambiguation)) [![](https://i.imgur.com/VVM9HUj.png "#Convertable_to_Mud")](https://minecraft.wiki/w/Dirt_(disambiguation)) | [![](https://i.imgur.com/kWW4te3.png "Mud")](https://minecraft.wiki/w/Mud) | [Water](https://minecraft.wiki/w/Water_(disambiguation)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/gcBfCfl.png "#Convertable_to_Mud")](https://minecraft.wiki/w/Dirt_(disambiguation)) [![](https://i.imgur.com/TUWlVy7.png "#Convertable_to_Mud")](https://minecraft.wiki/w/Dirt_(disambiguation)) [![](https://i.imgur.com/VVM9HUj.png "#Convertable_to_Mud")](https://minecraft.wiki/w/Dirt_(disambiguation)) | [![](https://i.imgur.com/hfcVCUl.png "Soul Soil")](https://minecraft.wiki/w/Soul_Sand) | [Nether Portal](https://minecraft.wiki/w/Nether_Portal_(block)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/fPPHAbJ.png "#Sand")](https://minecraft.wiki/w/Sand_(disambiguation)) [![](https://i.imgur.com/EBMj9LI.png "#Sand")](https://minecraft.wiki/w/Sand_(disambiguation)) | [![](https://i.imgur.com/8Tt7KDi.png "Soul_Sand")](https://minecraft.wiki/w/Soul_Sand) | [Nether Portal](https://minecraft.wiki/w/Nether_Portal_(block)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/gEQxZYr.png "Campfire (Lit)")](https://minecraft.wiki/w/Campfire) | [![](https://i.imgur.com/PIDuItr.png "Soul Campfire (Lit)")](https://minecraft.wiki/w/Campfire) | [Nether Portal](https://minecraft.wiki/w/Nether_Portal_(block)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/cWugdlj.png "Lantern")](https://minecraft.wiki/w/Lantern) | [![](https://i.imgur.com/tVOi3Oj.png "Soul Lantern")](https://minecraft.wiki/w/Soul_Lantern) | [Nether Portal](https://minecraft.wiki/w/Nether_Portal_(block)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/5t5a1sb.png "Lava Bucket")](https://minecraft.wiki/w/Lava_Bucket) | [![](https://i.imgur.com/xgIwd3N.png "Bucket")](https://minecraft.wiki/w/Bucket) [![](https://i.imgur.com/N4rmOCR.png "Obsidian")](https://minecraft.wiki/w/Obsidian) | [Water](https://minecraft.wiki/w/Water_(disambiguation)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/N4rmOCR.png "Obsidian")](https://minecraft.wiki/w/Obsidian) | [![](https://i.imgur.com/x0q0Nn7.png "Crying Obsidian")](https://minecraft.wiki/w/Crying_Obsidian) | [Nether Portal](https://minecraft.wiki/w/Nether_Portal_(block)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/2XBFG24.png "Powder Snow Bucket")](https://minecraft.wiki/w/Powder_Snow_Bucket) | [![](https://i.imgur.com/xgIwd3N.png "Bucket")](https://minecraft.wiki/w/Bucket) [![](https://i.imgur.com/preZXBk.png "Ice")](https://minecraft.wiki/w/Ice) | [Water](https://minecraft.wiki/w/Water_(disambiguation)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/s2S3AaF.png "Torch")](https://minecraft.wiki/w/Torch) | [![](https://i.imgur.com/BANVBzs.png "Soul Torch")](https://minecraft.wiki/w/Soul_Torch) | [Nether Portal](https://minecraft.wiki/w/Nether_Portal_(block)) |
| `1.20.5+` | `v1.5.0+` | [![](https://i.imgur.com/CFnME7F.png "Water Bucket")](https://minecraft.wiki/w/Water_Bucket) | [![](https://i.imgur.com/xgIwd3N.png "Bucket")](https://minecraft.wiki/w/Bucket) [![](https://i.imgur.com/preZXBk.png "Ice")](https://minecraft.wiki/w/Ice) | [Powder Snow](https://minecraft.wiki/w/Snow_(disambiguation)) |
</details>



<br></br>
### NBT Tags

<details>
<summary> Auto Planting </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.5+` | `v1.5.0+` | auto_planting: `<"..." \| {function: "..." (optional), run_command: "..." (optional)}>` | Runs a command when the [Item](https://minecraft.wiki/w/Item_(entity)) reaches `Age: 5000s` |
</details>

<details>
<summary> Fox Useable </summary>

| MC Version | DP Update | Custom Data Tags | Description |
| :-: | :-: | :- | :- |
| `1.20.5+` | `v1.5.0+` | fox_useable: `<"#COMMAND" \| {#/FOX_USE_ACTIONS} \| [<"#COMMAND" \| {#/FOX_USE_ACTIONS}>]>` | Defines how [foxes](https://minecraft.wiki/w/Fox) use items <br></br><br>`#FOX_USE_ACTIONS}` uses the following parameters:</br><br>`chance: ... (optional)`, `command: "..." (optional)`, `consume: <false \| true> (optional)`, `function: "..." (optional)`, `interval: ... (optional)` |
</details>



<br></br>
### Objectives

<details>
<summary> Perm Lvl </summary>

| MC Versions | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.1.0+` | caveat.perm_lvl | Sets permissions to be used with [command_book](https://github.com/GenMode/Minecraft/wiki/Caveat#items) commands. <br></br><br>Note:</br><br>- Running a `commang_book` command while in creative mode automatically sets your `perm_lvl` score to `2`</br> |
</details>



<br></br>
### Predicates

<details>
<summary> Trigger </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.1.0 to v1.4.1` | caveat:trigger/`...` | Meant to be referenced in ["minecraft:tick"](https://minecraft.wiki/w/Advancement_definition) advancements <br></br><br>Can use the following parameters:</br><br>`pet_mob`</br> |
| `1.20.5 to 1.21` | `v1.5.0 to v1.5.6` | caveat:trigger/`...` | Meant to be referenced in ["minecraft:tick"](https://minecraft.wiki/w/Advancement_definition) advancements <br></br><br>Can use the following parameters:</br><br>`claimed_grave`, `disarmed_tnt`, `dismounted_villager`, `dyed_shulker`, `fed_magma_cube`, `fed_slime`, `fed_snow_golem`, `made_item_frame_invisible`, `named_chest`, `pet_mob`, `reclaimed_potion`, `repaired_anvil`, `replaced_snow_golem_pumpkin`, `returned_from_end_through_void`, `robbed_grave`, `sat_down`, `swapped_with_mob`</br> |
| `1.21 to 1.21.1` | `v1.6.0 to v1.6.3` | caveat:trigger/`...` | Meant to be referenced in ["minecraft:tick"](https://minecraft.wiki/w/Advancement_definition) advancements <br></br><br>Can use the following parameters:</br><br>`claimed_grave`, `disarmed_tnt`, `dismounted_villager`, `dyed_block`, `dyed_shulker`, `fed_magma_cube`, `fed_slime`, `fed_snow_golem`, `made_item_frame_invisible`, `named_chest`, `pet_mob`, `reclaimed_potion`, `repaired_anvil`, `replaced_snow_golem_pumpkin`, `returned_from_end_through_void`, `robbed_grave`, `sat_down`, `swapped_with_mob`</br> |
| `1.20.5 to 1.21.5` | `v1.7.0 to v1.7.8` | caveat:trigger/`...` | Meant to be referenced in ["minecraft:tick"](https://minecraft.wiki/w/Advancement_definition) advancements <br></br><br>Can use the following parameters:</br><br>`claimed_grave`, `disarmed_tnt`, `dismounted_villager`, `dyed_block`, `dyed_shulker`, `equipped_leather_while_invisible`, `fed_magma_cube`, `fed_slime`, `fed_snow_golem`, `made_item_frame_invisible`, `named_chest`, `pet_mob`, `reclaimed_potion`, `repaired_anvil`, `replaced_snow_golem_pumpkin`, `returned_from_end_through_void`, `robbed_grave`, `sat_down`, `swapped_with_mob`</br> |
| `1.21.6+` | `v1.8.0+` | caveat:trigger/`...` | Meant to be referenced in ["minecraft:tick"](https://minecraft.wiki/w/Advancement_definition) advancements <br></br><br>Can use the following parameters:</br><br>`claimed_grave`, `disarmed_tnt`, `dismounted_villager`, `dyed_block`, `dyed_shulker`, `equipped_leather_while_invisible`, `fed_magma_cube`, `fed_slime`, `fed_snow_golem`, `made_item_frame_invisible`, `named_chest`, `pet_mob`, `reclaimed_potion`, `repaired_anvil`, `replaced_snow_golem_pumpkin`, `returned_from_end_through_void`, `robbed_grave`, `sat_down`, `swapped_equipment_with_armor_stand`, `swapped_with_mob`</br> |
</details>



<br></br>
### Storages

<details>
<summary> Kits </summary>

Stores kits that can be accessed by the `command_book`.

Note:
- `kits[{id: "starter"}]` is given to players on load-up

| MC Version | DP Update | Name | Path | Description | NBT Data |
| :-: | :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.1.0+` | caveat:store | kits[{`...`}] | Stores kits that can be claimed with the `/kit` [command_book](https://github.com/GenMode/Minecraft/wiki/Caveat#items) command. <br></br><br>Note:</br><br>- Any data stored in `id: "starter"` will also be given to the player upon first loadup</br> | {`id: "..."`, `items: [{...}]`} |
</details>

<details>
<summary> Lists </summary>

Stores lists that can be accessed by the `command_book`

| MC Version | DP Update | Name | Path | Description | NBT Data |
| :-: | :-: | :-: | :- | :- | :- |
| `1.20.2+` | `v1.1.0+` | caveat:store | lists[{`...`}] | Stores lists that can be viewed with the `/list` [command_book](https://github.com/GenMode/Minecraft/wiki/Caveat#items) command | {`color: "..."`, `id: "..."`, `name: "..."`, `selector: "..." (optional)`, `translate: "..." (optional)`, `#DATA_SELECTORS (optional)`} <br></br><br>Inputs:</br><br>- [DATA_SELECTORS](https://github.com/GenMode/Minecraft_-continued-/wiki/Inputs#data-selectors)</br> |
</details>



<br></br>
<br></br>
# Settings & Commands

<details>
<summary> Options </summary>

| Pack Version | Command | Description | Parameters (default: true) | Parameters (default: false) | Macro Arguments |
| :-: | :- | :- | :- | :- | :- |
| `v0.0 to v0.9` | /function mob:settings | Toggles settings |
| `v1.0.0` | function gamerule:caveat/`...` | Toggles settings | `misc`, `mob_ai`, `mob_conversion`, `mob_drops`, `mob_spawning` | | {`set`: "`<true\|false\|default>`"} |
| `v1.1.0` | function gamerule:caveat/`...` | Toggles settings | `light_emitting`, `misc`, `mob_ai`, `mob_drops`, `mob_spawning`, `player_ai` `toggle_all` | `command_book` | {`set`: "`<true\|false\|default>`"} |
| `v1.2.0`| function gamerule:caveat/`...` | Toggles settings | `block_ai`, `light_emitting`, `misc`, `mob_ai`, `mob_drops`, `mob_spawning`, `player_ai`, `toggle_all` | `command_book`, `soft_hardcore` | {`set`: "`<true\|false\|default>`"} |
| `v1.3.0 to v1.4.1` | function gamerule:caveat/`...` | Toggles settings | `block_ai`, `light_emitting`, `misc`, `mob_ai`, `mob_drops`, `mob_spawning`, `player_ai`, `safe_explosions`, `toggle_all` | `command_book`, `soft_hardcore` | {`set`: "`<true\|false\|default>`"} |
| `v1.5.0+` | function gamerule:caveat/`...` | Toggles settings | `block_ai`, `gravestones`, `light_emitting`, `misc`, `mob_ai`, `mob_drops`, `mob_spawning`, `player_ai`, `safe_explosions`, `toggle_all` | `command_book`, `reader`, `soft_hardcore` | {`set`: "`<true\|false\|default>`"} |

**Other Options:**
| Pack Version | Command | Macro Arguments |
| :-: | :- | :- |
| `v1.5.0+` | function gamerule:caveat/reader_channel | {`set: "<actionbar \| subtitle \| title>"`} |
| `v1.5.0+` | function gamerule:caveat/reader_format | {`set: <"..." \| {#JSONTEXT}>`, `type: "<block\|entity>"`} |
| `v1.5.0+` | function gamerule:caveat/reader_mode | {`set: "<blocks\|blocks_and_entities\|entities>"`} |
</details>

<details open>
<summary> Uninstall </summary>

| Pack Version | Command |
| :-: | :- |
| `v0.0 to v0.9` | /function mob:uninstall |
| `v1.0.0+` | /function uninstall:caveat |
</details>


<br></br>
<br></br>
# History

<details>
<summary> [Expand] </summary>

| Version ID | Release Date | Changelog |
| :-: | :-: | :- |
| `1.16_v0.0` | `Jan-9th-2021` | **PLAYER ADITIONS:**<br>`Netherite Armor` gives `fire rez` buff</br> <br></br><br>**PASSIVE MOD ADITIONS:**</br><br>`Chickens` drop `feathers` as well as lay eggs • `Llamas` drop `wool` when killed • `Pigs` also drop `clay` when killed • `Turtles` sometimes drop `scute` when killed • `Skeleton Horses` can be `zombified` and `Zombie Horses` can be `cured`</br> <br></br><br>**NEUTRAL MOB ADITIONS:**</br><br>Cure `Piglins` • `Piglins` aggro when you mine `quartz`</br> <br></br><br>**HOSTILE MOB ADITIONS:**</br><br>`Creepers` drop `Pigstep` when killed by `Skeleton` in `nether` • cure `Hoglins` • `Endermites` drop `end stone`, `ender pearls`, `ender eyes`, `chorus fruit`, `popped chorus fruit`, and `chorus flowers` when killed • `Endermites` turn into `Shulkers` when they burrow into `purpur blocks` • `Phantoms` have a 0.1% chance of dropping an `elytra` • `Shulkers` can be dyed</br> <br></br><br>**MISC ADITIONS:**</br><br>`Splash Potions` of water fill `cauldrons`, `harden concrete`, `cool lava`, and clean `Shulkers`</br> |
| `1.16_v0.1` | `Jan-16th-2021` | **MISC UPDATES & TWEAKS:**<br>Optimized code • `Potions` can be re-captured • tweaked `Endermite` Drops</br> <br></br><br>**NEUTRAL MOB UPDATES:**</br><br>`Bees` drop `honey combs` • `Bees` drop `honey`</br> <br></br><br>**HOSTILE MOB UPDATES:**</br><br>`Guardians` can be turned into `Elder Guardians` • `Blazes` randomly spawn in the `Nether` • `Wither Skeletons` randomly spawn in the `Nether` • `Guardians` randomly spawn in the `Ocean` • `Endermite` randomly spawn after killing `Endermen` • `Witches` drop `Luck Potions`</br> |
| `1.16_v0.2` | `Feb-13th-2021`| **MUSIC UPDATE & TWEAKS:**</br><br>Minor spawning tweaks</br> <br></br><br>**PASSIVE MOB UPDATES:**</br><br>`Villagers` follow when holding `emerald blocks` • you can ride tamed `llamas` when holding a `carrot on a stick`</br> |
| `1.16_v0.3` | `Mar-13th-2021` | Added 1.15 Compatability • added `Uninstall` Command<br>Removed `Direct Download` (See Profile Page for Details)</br> |
| `1.16_v0.4` | `Mar-20th-2021` | Added `Settings` Page • (added back `Direct Download` file. PMC fixed the issue)  |
| `1.16_v0.5` | `Mar-28th-2021` | Added `Gen API` compatability • added `Server Utilities` compatability  |
| `1.17_v0.6` | `Aug-15th-2021` | **MISC:**<br>Optimized `Code` • updated to 1.17 • fixed longstanding bug where the `1.15 version` of the `datapack` wouldn't run • set the default to the `experimental spawn mechanics` to disabled • fixed mistaken texts in the `settings` display • added compatability with "[Armored Elytras](https://www.planetminecraft.com/data-pack/gen-s-armored-elytras-datapack/)" • fixed `Water Potion` Effects</br> <br></br><br>**ENTITIES:**</br><br>`Glowsquids` actually glow (when not damaged) • `Goats` drop `light_gray wool` • `Goats` drop `mutton` • `Glow Berries` give the `Night Vision` effect when eaten now</br> |
| `1.18_v0.7` | `Jan-3rd-2023` | Misc bug fixes • made compatible with 1.18  |
| `1.19_v0.8` | `Oct-28th-2024` | Updated to Minecraft `1.19` |
| `1.20_v0.9` | `Oct-29th-2024` | Updated to Minecraft `1.20` |
| `1.20_v1.0.0` | `Sep-5th-2026` | **MISC:**<br>Made compatible with [Developer Tools](https://github.com/GenMode/Minecraft/wiki/Data-API) version `0.1`</br> <br></br><br>**ENTITIES**:</br><br>Added `mob_silencing` and `Skeleton` zombifying</br><br>Removed `Chickens` dropping feathers, `Piglins` agroing when `Quartz` is mined, and Villagers following when holding a Block of Emerald</br><br>Reverted `Goat`, `Llama`, `Phantom`, `Pig`, `Turtle`, and `Witch` drop loot back to normal</br><br>Updated `Shulker` dyeing and `Skeleton` zombifying</br><br>Updated `Bee`, `Creeper`, and `Endermite` drop loot</br> <br></br><br>**ITEMS:**</br><br>Added `Golden Carrots` giving night vision when consumed</br><br>Removed `Glow Berries` giving night_vision when consumed</br><br>Updated `Netherite Armor`: fire resistance effect now lasts 10sec</br> |
| `1.20_v1.1.0` | `Sep-12th-2026` | **MISC:**<br>Incorporated `petting` mechanic from [Better Babies](https://github.com/GenMode/Minecraft/wiki/Better-Babies) and `sheep_painting` mechanic from [Sheep Painter](https://www.planetminecraft.com/data-pack/gen-s-sheep-painter-datapack/)</br><br>Incorporated `command book`, `perfect_spawn`, `player_backup`, `starter_kit`, and `visible_health` mechanics from [Server Utilities](https://www.planetminecraft.com/data-pack/gen-s-player-commands/)</br> |
| `1.20_v1.2.0` | `Sep-19th-2026` | **MISC:**<br>Added `soft_hardcore` setting</br><br>`Experiences Orbs` now combine when spawned next to each other</br> <br></br><br>**BLOCKS:**</br><br>`Bricks`, `Concrete`, `Path`, `Prismarine`, `Polished Blocks`, `Smooth Stone`, and `Tiles` give `players` and `mounts` speed boost when walked on • `Stonecutter` now deals damage to mobs • Water Cauldrons now deal damage to Endermen</br> <br></br><br>**ENTITIES:**</br><br>`Aquatic` mobs can now breathe air when given `Water Breathing` effects • `Boats` and `Minecarts` are silenced when moving over `wool` blocks • `Cats`, `Ocelots`, and `Polar Bears` fish when standing in `water` • `Cave Spiders` now spawn randomly below `Y=50` • `Creepers` now have a rare chance of spawning `charged` • `Hoglin Jockeys` are no longer baby exclusive • Mobs named `"Clear"` will have their `CustomNames` removed • `Rabbits` have a small chance to spawn as `The Killer Bunny` again • `Saddled` mobs stop moving without a passenger • `Skeletons`, `Vexes`, `Vindicators`, and `Zombies` now have an expanded pool of `equipment` they can spawn with • `Snow Golems` now have a small chance of spawning in `cold biomes` • When a `Wandering Trader` spawns a notification is now sent to nearby players</br><br>`Armor Stands` and `Items` now display their CustomName when spawned in • `Armor Stands` now show arms by default</br><br>`Foxes` now break tripwire when holding `Shears` • `Foxes` now brush suspicious sediment when holding a `Brush` • `Foxes` now flatten dirt when holding a `Shovel` • `Foxes` now leash themselves to a fence when holding a `Lead` • `Foxes` now plant items they're holding • `Foxes` now play sounds when holding `Bells` or `Goat Horns` • `Foxes` now put `Saddles` on rideable mobs • `Foxes` now mount rideable mobs when holding a `Carrot on a Stick` • `Foxes` now ride `Striders` when holding a `Warped Fungus on a Stick` • `Foxes` now roll fishing loot when holding a `Fishing Rod` • `Foxes` now teleport randomly when holding an `Ender Pearl` • `Foxes` now till dirt when holding a `Hoe`</br><br>`Glow Item Frames` now emit light • `Items` now make a sound when landing on the ground • `Item Frames` now rotate counter clockwise when `shift + right-clicking` • `Item Frames` now turn invisible when using a `Potion of Invisibility` on them</br><br>`Villagers` can now mount rideable mobs • `Villagers` now convert to more `Illager` types when struck by lightning</br><br>Added `Boss Phantom` • added `Large Phantom`</br><br>Updated `Drowned` drop loot • updated `Husk` drop loot • updated `Shulker` drop loot • updated `Silverfish` drop loot • updated `Zombie` curing</br> <br></br><br>**ITEMS:**</br><br>Mobs now sawp places when hit by an `Ender Pearl`</br><br>Updated `Fireproof Armor` buff</br> <br></br><br>**PLAYERS:**</br><br>`Players` can now sit on command • `Players` now drop their heads when blown up by charged `Creeper`</br><br>Added `heartbeat` sound that plays when a `Player` reaches 6 health or below</br> |
| `1.20_v1.3.0` | `Sep-26th-2026` | **MISC:**<br>Added `safe_explosions` setting</br> <br></br><br>**BLOCKS:**</br><br>`Beds` heal Players when they sleep through the night  • `Fire` damages players when mined with bare hands</br><br>`TNT` can now be disarmed with `Shears` • `TNT` now displays a `fuse` timer above it when activated</br> <br></br><br>**ENTITIES:**</br><br>`Allays` now turn into `Vexes` when struck by lightning • `Bats`, `Cats`, `Foxes`, and `Villager`s now `regenerate` health when sleeping • `Magma Cubes` now grow in size when fed `Magma Cream` • `Skeletons` now spawn `Wither Skeletons` after dying with the `wither` effect • `Slime`s now grow in size when fed `Slime Balls`</br><br>`Foxes` now activate `Note Blocks` when holding a `Redstone Block` or `Redstone Torch` • `Foxes` now bucket up `Axolotls`, `Frogs`, and `Fish` when holding a `Water Bucket` • `Foxes` now light `Cakes`, `Candles`, and `Campfires` when holding an `Igniter` • `Foxes` now shear `Sheep` when holding `Shears` • `Foxes` now strip `Logs` when holding an `Axe` • `Foxes` now use `Spyglasses`</br> <br></br><br>**ITEMS:**</br><br>`Clocks` now display time and daycount when held • `Compasses` now display the player's direction and coordinates when held • `Maps` now display biome, coordinates, and weather when held</br> <br></br><br>**PLAYERS:**</br><br>`Players` now return to spawn when falling into `The Void` while in `The End` dimension</br> |
| `1.20_v1.3.1` | `Oct-3rd-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `0.2` |
| `1.20_v1.3.2` | `Oct-11th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.3.0` |
| `1.20_v1.3.3` | `Oct-17th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.3.1` |
| `1.20_v1.4.0` | `Nov-7th-2026` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.4.0`</br> <br></br><br>**BLOCKS:**</br><br>`Anvils` can now be repaired with `Iron` • `Campfires` now `heal` nearby players</br> <br></br><br>**ENTITIES:**</br><br>`Foxes` now compost items in the `Composter` • `Strays` spawn when a `Skeleton` dies from freezing</br> <br></br><br>**ITEMS:**</br><br>Updated `Command Book` commands</br> |
| `1.20_v1.4.1` | `Nov-14th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.4.1` |
| `1.20_v1.5.0` | `Nov-21st-2026` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.0` • incorporated block and entity `display` mechanics from [Reader](https://github.com/GenMode/Minecraft/wiki/%5BCLOSED%5D-%E2%80%90-Reader)</br> <br></br><br>**BLOCKS:**</br><br>`Chests` can now be renamed using `Name Tags` • `Doors` that are next to eachother can now `open/close` together</br> <br></br><br>**ENTITIES:**</br><br>`Zombies` converted from `Wither Skeletons` are now `20%` larger</br><br>`Projectiles` can now activate `Note Blocks` • `Projectiles` now have a larger list of blocks they can break</br> <br></br><br>**ITEMS:**</br><br>`Items` now convert when thrown into `Nether Portals`, `Powder Snow`, or` Water` • `Items` now `plant` themselves when on the ground • light emitting `Items` now emit `light` when held or thrown</br><br>Updated `Armor Set` buffs</br> <br></br><br>**PLAYERS:**</br><br>`Players` now leave a `gravestone` on death</br> <br></br><br>**PREDICATES:**</br><br>Updated `Trigger`</br> |
| `1.20_v1.5.1` | `Dec-12th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.1` <br></br><br>**BLOCKS:**</br><br>Removed `Doors` opening together `(bugged)`</br> |
| `1.20_v1.5.2` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.2`</br> <br></br><br>**ENTITIES:**</br><br>Reverted changes to `Bee`, `Endermite`, `Shulker`, and `Silverfish` mob drops</br><br>Updated `Sheep Painter`</br> |
| `1.20_v1.5.3` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.3` |
| `1.20_v1.5.4` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.4` |
| `1.20_v1.5.5` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.5`</br> <br></br><br>**ENTITIES:**</br><br>Updated `petting`</br> |
| `1.20_v1.5.6` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.6` |
| `1.21_v1.6.0` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.0`</br> <br></br><br>**BLOCKS:**</br><br>`Campfires` now eqtinguish when exposed to `Rain` • `Plants` now grow faster in the rain • some `blocks` can now be dyed by using `dye items` on them</br> <br></br><br>**ENTITIES:**</br><br>`Breeze` now spawn above `Y=128` • `Foxes` now use `Firework Rockets` • `Skeletons` convert into `Bogged` when underwater in a `Swamp` biome</br> <br></br><br>**ITEMS:**</br><br>`Redstone Block` and `Redstone Torch` items now toggle `Copper Bulbs` when collided with</br><br>Updated `Auto Planting`</br> <br></br><br>**PREDICATES:**</br><br>Updated `Trigger`</br> |
| `1.21_v1.6.1` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.1` |
| `1.21_v1.6.2` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.2` |
| `1.21_v1.6.3` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.3` |
| `1.21_v1.7.0` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.7.0`</br> <br></br><br>**ENTITIES:**</br><br>Updated `fox` shearing</br> <br></br><br>**ITEMS:**</br><br>`Leather Armor` is now affected by `Invisibility`</br> <br></br><br>**PREDICATES:**</br><br>Updated `Trigger`</br> |
| `1.21_v1.7.1` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.7.1` |
| `1.21_v1.7.2` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.7.2` |
| `1.21_v1.7.3` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.0`</br><br>Updated `Reader`</br> <br></br><br>**BLOCKS:**</br><br>Readded `Doors` opening together</br> <br></br><br>**ITEMS:**</br><br>Updated `Auto Planting`</br> |
| `1.21_v1.7.4` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.1` |
| `1.21_v1.7.5` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.2` |
| `1.21_v1.7.6` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.3` |
| `1.21_v1.7.7` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.4` |
| `1.21_v1.7.8` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.5`</br> <br></br><br>**BLOCKS:**</br><br>Updated `Dyeable Blocks`</br> <br></br><br>**ENTITIES:**</br><br>Updated `petting` and `Sheep Painter`</br> |
| `1.21_v1.8.0` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.0`</br> <br></br><br>**ENTITIES:**</br><br>`Armor Stands` can now swap all `equipment` at once • `Flying Mobs` now fly faster when given the `speed effect` • `Foxes` now `leash` themselves to other mobs too</br><br>Updated `petting`</br> <br></br><br>**ITEMS:**</br><br>`Water Potions` can now hydrate `Dried Ghasts`</br> <br></br><br>**PREDICATES:**</br><br>Updated `Trigger`</br> |
| `1.21_v1.8.1` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.1` |
| `1.21_v1.8.2` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.2` |
| `1.21_v1.8.3` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.3` |
| `1.21_v1.9.0` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.4`</br> <br></br><br>**ENTITIES:**</br><br>`Armor Stands` now turn into `Mannequins` when named with a `Name Tag`</br> |
| `1.21_v1.9.1` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.5` |
| `1.21_v1.9.2` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.6` |
| `1.21_v1.9.3` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.7` |
| `1.21_v1.9.4` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.0` |
| `1.21_v1.10.0` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.1`</br> <br></br><br>**ENTITIES:**</br><br>`Particles` now display over `AgedLocked` mobs when holding a `Golden Dandelion`</br> <br></br><br>**ITEMS:**</br><br>Updated `Auto Planting`</br> |
| `26.1_v1.10.1` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.2` |
| `26.1_v1.10.2` | `TBA` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.3` |
</details>



<br></br>
<br></br>
# Gallery

| Screenshots |
| :-: |
| [![](https://i.imgur.com/Vy7mZKD.png "A sitting mannequin")](https://i.imgur.com/pKOaEdc.png) [![](https://i.imgur.com/ehpINvI.png "A fox riding a horse")](https://i.imgur.com/58XDJe9.png) [![](https://i.imgur.com/1GUXdna.png "A glow squid emitting light")](https://i.imgur.com/1699P70.png) [![](https://i.imgur.com/3cnZ9Bk.png "Player gravestone")](https://i.imgur.com/9KnaWqq.png) [![](https://i.imgur.com/988g1Cv.png "Invisible item frame")](https://i.imgur.com/v64Sds5.png) [![](https://i.imgur.com/WtovOgV.png "Riding a llama")](https://i.imgur.com/GAcYQs4.png) [![](https://i.imgur.com/65BbrHU.png "Petting a wolf")](https://i.imgur.com/T4QaWFL.png) [![](https://i.imgur.com/VVMp8j3.png "Dyeing a shulker")](https://i.imgur.com/y2qQ7iW.png) [![](https://i.imgur.com/H2g7hzQ.png "Trader spawn message")](https://i.imgur.com/nUD8iJX.png) [![](https://i.imgur.com/5sthOMZ.png "Villager being transported by a nautilus")](https://i.imgur.com/WdD8Jel.png) |

| | Legacy Datapacks |
| :-: | :-: |
| Entity Tweaks | [![](https://i.imgur.com/bsmFHR6.png "Shulker dyed red")](https://i.imgur.com/VKNwOTy.png) [![](https://i.imgur.com/dRvAjsR.png "Chicken dropping a feather")](https://i.imgur.com/SXwdfGu.png) [![](https://i.imgur.com/tSlLzXx.png "Netherite armor set boost")](https://i.imgur.com/IV1q42X.png) [![](https://i.imgur.com/x0PDJHm.png "A potion being captured")](https://i.imgur.com/nZOQ9U4.png) |
| Reader | [![](https://i.imgur.com/9S9PRcT.png "An older prototype version of the pack")](https://i.imgur.com/GUEX1dA.png) [![](https://i.imgur.com/kvrT8Ha.png "Ice Block")](https://i.imgur.com/r5Y9WAm.png) [![](https://i.imgur.com/7iElYjb.png "Spruce Planks")](https://i.imgur.com/LDDwD65.png) [![](https://i.imgur.com/EfTOvHf.png "Azalea Leaves")](https://i.imgur.com/xwME8qP.png) [![](https://i.imgur.com/yG2z0Fa.png "Mushrooms")](https://i.imgur.com/JSI2J6H.png) [![](https://i.imgur.com/FzD2kfG.png "Chicken")](https://i.imgur.com/7lTN2F2.png) [![](https://i.imgur.com/uMZ7wLe.png "Plants")](https://i.imgur.com/QcecHao.png) [![](https://i.imgur.com/EjAlOgx.png "End Portal Frame")](https://i.imgur.com/Tvm45TH.png) [![](https://i.imgur.com/XDTSraN.png "Pond")](https://i.imgur.com/MW8ktEo.png) |
| Self Placing Objects | [![](https://i.imgur.com/5IM8KIO.png "A sapling on the ground")](https://i.imgur.com/712VoxS.png) [![](https://i.imgur.com/68moCCZ.png "A placed sapling")](https://i.imgur.com/J1i5EzO.png) [![](https://i.imgur.com/k7Yjwrb.png "A placed chorus flower")](https://i.imgur.com/CJIvgBF.png) |
| Server Utilities | [![](https://i.imgur.com/bcWLUMi.png "A command being written in a command book")](https://i.imgur.com/amvBnM3.png) [![](https://i.imgur.com/JA60pJF.png "Help screen listing available commands")](https://i.imgur.com/AbrxOrd.png) [![](https://i.imgur.com/VWjE5QW.png "Starter kit feedback text")](https://i.imgur.com/5VFnJP9.png) [![](https://i.imgur.com/ofS4n8F.png "List of warps")](https://i.imgur.com/LYP4bwQ.png) |
| Sheep Painter | [![](https://i.imgur.com/oqcEuq0.png "Dyed sheep")](https://i.imgur.com/dAsxOc9.png) [![](https://i.imgur.com/PEA0tp8.png "Renamed nametag")](https://i.imgur.com/bWH4k5H.png) [![](https://i.imgur.com/mbjthRA.png "Renaming a sheep")](https://i.imgur.com/Agy89HG.png) [![](https://i.imgur.com/9gdgXYd.png "Dying a renamed sheep")](https://i.imgur.com/ZVURHrN.png) [![](https://i.imgur.com/VNZpSZd.png "Red sheep dying blocks red")](https://i.imgur.com/hN2wvG1.png) [![](https://i.imgur.com/75GOALX.png "Cyan sheep dying blocks cyan")](https://i.imgur.com/ri9T64n.png) [![](https://i.imgur.com/xmHXnhJ.png "Yellow sheep dying blocks yellow")](https://i.imgur.com/wkuhXx9.png) [![](https://i.imgur.com/MVQMnd9.png "Blocks dyed by sheep")](https://i.imgur.com/DPWsnJL.png) |



<br></br>
<br></br>