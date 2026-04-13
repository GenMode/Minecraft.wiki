# About
*Welcome to the Agriculture Expanded wiki*

| **[WIP]** Agriculture Expanded |
| :-: |
| [![](https://i.imgur.com/kmPgqTG.png "Title card for Agriculture Expanded")](https://i.imgur.com/bQsXTvm.png) <br></br><br>**Edition:** [Java Edition](https://minecraft.wiki/w/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Type:** [Datapack](https://minecraft.wiki/w/Data_Pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Release Date:** `TBA`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Latest Update:** `TBA`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Versions:**</br> <br>[1.20](https://minecraft.wiki/w/Java_Edition_1.20)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Dependencies:**</br><br>[![](https://i.imgur.com/uIbgx5p.png "Gen Assets")](https://github.com/GenMode/Minecraft/wiki/Gen-Assets) [![](https://i.imgur.com/3Fb8NMv.png "Data API")](https://github.com/GenMode/Minecraft/wiki/Data-API)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Downloads:**</br><br>• [Modrinth](https://modrinth.com/project/ZVa2YKwE)</br> |

A lot of [Minecraft](https://minecraft.wiki/w/Minecraft) features are underdeveloped especially its fishing, farming and breeding. This datapack is a combination of three different datapacks of mine bringing improvements that hopefully solve that issue. 


<details>
<summary> Legacy </summary>

<br></br>
<br></br>
# Features
### Custom Development Support
<details>
<summary> Custom Genes </summary>

Instead of being hardcoded into the datapack, genes are instead uploaded to an NBT [storage](https://minecraft.wiki/w/Commands/data#Storage). This allows for custom [genes](https://github.com/GenMode/Minecraft/wiki/Agriculture-Expanded/#entities) for anyone who wants to add any. 

<br></br>
Commands to add genes:
| MC Version | DP Update | Function | Description | Macro Arguments |
| :-: | :-: | :- | :-: | :- |
| `1.20.2+` | `v1.0.0+` | gen_agrex:run/genetics/add | Sets the gene's name so it can be selected through data | {`id`:`"..."`} |
| `1.20.2+` | `v1.0.0+` | gen_agrex:run/genetics/add | Sets how the name is displayed in the [Rancher's Manual](https://github.com/GenMode/Minecraft/wiki/Agriculture-Expanded/#items) | {`Name`:`'{"...":"..."}'`} |
| `1.20.2+` | `v1.0.0+` | gen_agrex:run/genetics/add | Sets the range of possible values a gene can have | {`score`:{`min:#`, `max:#`}} |
| `1.20.2+` | `v1.0.0+` | gen_agrex:run/genetics/add | Tells the gene what mob this gene belongs to | {`type`:`"#NAMESPACE:MOB"`} |
| `1.20.2+` | `v1.0.0+` | gen_agrex:run/genetics/add | Sets the starting value for a gene | {`value`:`#`} |
| `1.20.2+` | `v1.0.0+` | gen_agrex:run/genetics/add | Sets the starting value for a gene | {value:{`min:#`, `max:#`}} |
| `1.20.2+` | `v1.0.0+` | gen_agrex:run/genetics/add | Sets the value for a gene | {value:{`entity:"#NAME"`, `nbt:"#PATH"`}} |

<br></br>
Notes:
- All breedable mobs have the potential for genes even modded ones
- Giving a mob the tag `data.Entity` will prevent it from gaining these genes
</details>


<br></br>
### Blocks
<details>
<summary> Crafter </summary>

| Agrarian's Workbench |
|:-:|
| [![](https://i.imgur.com/xhcSlrk.png)](https://i.imgur.com/asPk3iQ) <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>Stackable: Yes (64)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>[Tool](https://minecraft.wiki/w/Tool):</br><br>[![](https://i.imgur.com/5yubML9.png)](https://minecraft.wiki/w/Axe)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>[Transparent](https://minecraft.wiki/w/Opacity): No</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>Flammable: Yes</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>Usable Items:</br><br>![](https://i.imgur.com/lkCuaJy.png)[Dyes](https://minecraft.wiki/w/Dye)</br><br>![](https://i.imgur.com/ohy7bpA.png)[Logs](https://minecraft.wiki/w/Log)</br>|

**Obtaining:**
You get an Agrarian's Workbench by trowing a [log](https://minecraft.wiki/w/Log) item on top of a crafting table. There are 10+ design versions based on which log you use and you can `sneak`+`right-click` to swap them out. When breaking you can use any item, but an [axe](https://minecraft.wiki/w/Axe) works fastest.
</details>


<br></br>
### Gameplay
<details>
<summary> Fishing </summary>

| Biome Group | Cage | Fish | Junk | Treasure |
| :-: | :-: | :-: | :-: | :-: |
| `Caves` | TBA | TBA | [![](https://i.imgur.com/4SNGHlV.png "#Foliage 15.0% (ONLY in lush_caves)")]() [![](https://i.imgur.com/i7wncRM.png "Bone 14.3% (lush_caves: 12.0%) ")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 14.3% (lush_caves: 12.0%)")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/SmObU38.png "Flower Pot 14.3% (lush_caves: 12.0%)")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 14.3% (lush_caves: 12.0%)")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 14.3% (lush_caves: 12.0%)")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/86ZGR36.png "Glow Ink Sac 7.1% (lush_caves: 6.0%)")](https://minecraft.wiki/w/Glow_Ink_Sac) [![](https://i.imgur.com/CM4umNU.png "Moss Block 7.1% (lush_caves: 6.0%)")](https://minecraft.wiki/w/Moss_Block) [![](https://i.imgur.com/2IOfes6.png "Stick 7.1% (lush_caves: 6.0%)")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 7.1% (lush_caves: 6.0%)")](https://minecraft.wiki/w/String)[![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Cold Oceans` | TBA | TBA | [![](https://i.imgur.com/sdngb3a.png "#Foliage 15.0%")]() [![](https://i.imgur.com/i7wncRM.png "Bone 8.0%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 8.0%")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/nbA6Khr.png "Feather 8.0%")](https://minecraft.wiki/w/Feather) [![](https://i.imgur.com/SmObU38.png "Flower Pot 8.0%")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 8.0%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 8.0%")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/KlibJKk.png "Seagrass 8.0%")](https://minecraft.wiki/w/Seagrass) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 8.0%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 4.0%")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/QHusNff.png "Kelp 4.0%")](https://minecraft.wiki/w/Kelp) [![](https://i.imgur.com/6LcawbB.png "Note in a Bottle 4.0%")](https://i.imgur.com/6LcawbB.png) [![](https://i.imgur.com/2IOfes6.png "Stick 4.0%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 4.0%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Deep Dark` | TBA | TBA | [![](https://i.imgur.com/oKcyWQ1.png "Glow Lichen 15.0%")](https://minecraft.wiki/w/Glow_Lichen) [![](https://i.imgur.com/i7wncRM.png "Bone 14.0%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 14.0%")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/5KZluRZ.png "Sculk Vein 14.0%")](https://minecraft.wiki/w/Sculk_Vein) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 14.0%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/86ZGR36.png "Glow Ink Sac 7.0%")](https://minecraft.wiki/w/Glow_Ink_Sac) [![](https://i.imgur.com/CM4umNU.png "Moss Block 7.0%")](https://minecraft.wiki/w/Moss_Block) [![](https://i.imgur.com/nmWlZuZ.png "Sculk 7.0%")](https://minecraft.wiki/w/Sculk) [![](https://i.imgur.com/nRSbcid.png "String 7.0%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Deserts` | TBA  | TBA | [![](https://i.imgur.com/9n7qZwP.png "#Foliage 15.0% (ONLY in #savannas)")]() [![](https://i.imgur.com/i7wncRM.png "Bone 11.1% (savanna: 9.3%)")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 11.1% (savanna: 9.3%)")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/SmObU38.png "Flower Pot 11.1% (savanna: 9.3%)")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 11.1% (savanna: 9.3%)")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 11.1% (savanna: 9.3%)")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 11.1% (savanna: 9.3%)")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 11.1% (savanna: 9.3%)")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/1yIBzpU.png "Dead Bush 5.6% (NOT in savannas)")](https://minecraft.wiki/w/Dead_Bush) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 5.6% (savanna: 4.7%)")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/2IOfes6.png "Stick 5.6% (savanna: 4.7%)")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 5.6% (savanna: 4.7%)")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Forests` | TBA | TBA | [![](https://i.imgur.com/8Tfr1hV.png "#Foliage 15.0%")]() [![](https://i.imgur.com/i7wncRM.png "Bone 8.4%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 8.4%")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/nbA6Khr.png "Feather 8.4%")](https://minecraft.wiki/w/Feather) [![](https://i.imgur.com/SmObU38.png "Flower Pot 8.4%")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 8.4%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 8.4%")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 8.4%")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 8.4%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 4.2%")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/CM4umNU.png "Moss Block 4.2%")](https://minecraft.wiki/w/Moss_Block) [![](https://i.imgur.com/2IOfes6.png "Stick 4.2%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 4.2%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Freshwater` | TBA | TBA | [![](https://i.imgur.com/MTe5sQm.png "Sugar Cane 15.0% (ONLY in #rivers)")](https://minecraft.wiki/w/Sugar_Cane) [![](https://i.imgur.com/vcpDEVA.png "Sunflower 15.0% (ONLY in sunflower_plains)")](https://minecraft.wiki/w/Sunflower) [![](https://i.imgur.com/i7wncRM.png "Bone 8.4%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 8.4%")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/nbA6Khr.png "Feather 8.4%")](https://minecraft.wiki/w/Feather) [![](https://i.imgur.com/SmObU38.png "Flower Pot 8.4%")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 8.4%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 8.4%")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 8.4%")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 8.4%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 4.2%")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/CM4umNU.png "Moss Block 4.2%")](https://minecraft.wiki/w/Moss_Block) [![](https://i.imgur.com/2IOfes6.png "Stick 4.2%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 4.2%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Jungles` | TBA | TBA | [![](https://i.imgur.com/nzYqESX.png "#Foliage 15.0%")]() [![](https://i.imgur.com/9oFiYqO.png "Bamboo 6.7%")](https://minecraft.wiki/w/Bamboo) [![](https://i.imgur.com/i7wncRM.png "Bone 6.7%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 6.7%")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/nbA6Khr.png "Feather 6.7%")](https://minecraft.wiki/w/Feather) [![](https://i.imgur.com/SmObU38.png "Flower Pot 6.7%")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 6.7%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 6.7%")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 6.7%")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/nRSbcid.png "String 6.7%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 6.7%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/qFsoJO1.png "Cocoa Beans 3.3%")](https://minecraft.wiki/w/Cocoa_Beans) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 3.3%")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/CM4umNU.png "Moss Block 3.3%")](https://minecraft.wiki/w/Moss_Block) [![](https://i.imgur.com/2IOfes6.png "Stick 3.3%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nWsx962.png "Tripwire Hook 3.3%")](https://minecraft.wiki/w/Tripwire_Hook) | TBA |
| `Mushroom` | TBA | TBA | [![](https://i.imgur.com/2IOfes6.png "Stick 40%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 30%")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/p3h7cmH.png "Leather 20%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/i7wncRM.png "Bone 10%")](https://minecraft.wiki/w/Bone) | TBA |
| `Oceans` | TBA | TBA | [![](https://i.imgur.com/8Tfr1hV.png "#Foliage 15.0%")]() [![](https://i.imgur.com/i7wncRM.png "Bone 8.0%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 8.0%")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/nbA6Khr.png "Feather 8.0%")](https://minecraft.wiki/w/Feather) [![](https://i.imgur.com/SmObU38.png "Flower Pot 8.0%")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 8.0%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 8.0%")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/KlibJKk.png "Seagrass 8.0%")](https://minecraft.wiki/w/Seagrass) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 8.0%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 4.0%")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/QHusNff.png "Kelp 4.0%")](https://minecraft.wiki/w/Kelp) [![](https://i.imgur.com/6LcawbB.png "Note in a Bottle 4.0%")](https://i.imgur.com/6LcawbB.png) [![](https://i.imgur.com/2IOfes6.png "Stick 4.0%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 4.0%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Swamps` | TBA | TBA | [![](https://i.imgur.com/fsYr7cR.png "#Foliage 15.0%")]() [![](https://i.imgur.com/i7wncRM.png "Bone 6.5%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 6.5%")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/nbA6Khr.png "Feather 6.5%")](https://minecraft.wiki/w/Feather) [![](https://i.imgur.com/SmObU38.png "Flower Pot 6.5%")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 6.5%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 6.5%")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/6EiCllA.png "Lily Pad 6.5%")](https://minecraft.wiki/w/Lily_Pad) [![](https://i.imgur.com/CuZiEHH.png "Rotten Flesh 6.5%")](https://minecraft.wiki/w/Rotten_Flesh) [![](https://i.imgur.com/RCjZlxE.png "Vine 6.5%")](https://minecraft.wiki/w/Vine) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 6.5%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/6JDYxlN.png "Blue Orchid 3.2%")](https://minecraft.wiki/w/Flower) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 3.2%")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/2IOfes6.png "Stick 3.2%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 3.2%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](https://minecraft.wiki/w/Tool) | TBA |
| `Warm Oceans` | TBA | TBA | [![](https://i.imgur.com/nzYqESX.png "#Foliage 15.0%")]() [![](https://i.imgur.com/i7wncRM.png "Bone 7.3%")](https://minecraft.wiki/w/Bone) [![](https://i.imgur.com/iku3R63.png "Bowl 7.3%")](https://minecraft.wiki/w/Bowl) [![](https://i.imgur.com/E5ybXsm.png "#Corals 7.3%")](https://minecraft.wiki/w/Coral) [![](https://i.imgur.com/nbA6Khr.png "Feather 7.3%")](https://minecraft.wiki/w/Feather) [![](https://i.imgur.com/SmObU38.png "Flower Pot 7.3%")](https://minecraft.wiki/w/Flower_Pot) [![](https://i.imgur.com/p3h7cmH.png "Leather 7.3%")](https://minecraft.wiki/w/Leather) [![](https://i.imgur.com/OWuMH9Y.png "Leather Boots 7.3%")](https://minecraft.wiki/w/Leather_Boots) [![](https://i.imgur.com/KlibJKk.png "Seagrass 7.3%")](https://minecraft.wiki/w/Seagrass) [![](https://i.imgur.com/9C3h89y.png "Water Bottle 7.3%")](https://minecraft.wiki/w/Water_Bottle) [![](https://i.imgur.com/4ftpvut.png "Ink Sac 3.7%")](https://minecraft.wiki/w/Ink_Sac) [![](https://i.imgur.com/QHusNff.png "Kelp 3.7%")](https://minecraft.wiki/w/Kelp) [![](https://i.imgur.com/6LcawbB.png "Note in a Bottle 3.7%")](https://i.imgur.com/6LcawbB.png) [![](https://i.imgur.com/2IOfes6.png "Stick 3.7%")](https://minecraft.wiki/w/Stick) [![](https://i.imgur.com/nRSbcid.png "String 3.7%")](https://minecraft.wiki/w/String) [![](https://i.imgur.com/evnoh7M.png "Fishing Rods 0.5%")](https://minecraft.wiki/w/Fishing_Rod) [![](https://i.imgur.com/NLetnsR.png "Tools 0.5%")](hhttps://minecraft.wiki/w/Tool) | TBA |
</details>

<details>
<summary> Genetics </summary>

A [mob's](https://minecraft.wiki/w/Mob) genetics can be accessed through the [Rancher's Manual](https://github.com/GenMode/Minecraft/wiki/Agriculture-Expanded/#items). Breedable mobs are given (mostly loot-based) genetics that can be raised or lowered through [breeding](https://minecraft.wiki/w/Breeding). Each child will be produced with an average between its parents' stats then a "Mutation Rate" score will be rolled on top of that. The higher the mutation rate the more likely a gene's expression will increase or decrease from there.

**Notes:**
- You can customize genes with [commands](https://minecraft.wiki/w/Commands)
- [Horse](https://minecraft.wiki/w/Horse) stats and [Panda](https://minecraft.wiki/w/Panda) genes can be viewed with the Rancher's Manual as well
- If you want a mob exempt from the genetics system you can give it the [tag](https://minecraft.wiki/w/Commands/tag) "`data.Entity`" which disables that

| Gallery |
| :-: |
| [![](https://i.imgur.com/sNSnrc9.jpg "Posted to Twitter Jul-16-2023")](https://twitter.com/DatapackGen/status/1680815080597000193) |
</details>


<br></br>
### Items
<details>
<summary> Bait </summary>

These are items that can be utilized to provide some options when catching fish. In [Fishing Cages](https://github.com/GenMode/Minecraft/wiki/Agriculture-Expanded/#blocks) bait is utilized to initiate loot drops while with [fishing rods](https://minecraft.wiki/w/Fishing_Rod) bait removes [Junk & Treasure](https://minecraft.wiki/w/Fishing#Junk_and_treasure0) loot drops as well as ups chances to catch larger fish

| List |
| :-: |
| [![](https://i.imgur.com/Kz32rh8.png "Frogspawn")](https://minecraft.wiki/w/Frogspawn) [![](https://i.imgur.com/9U0dg0x.png "Rotten Flesh")](https://minecraft.wiki/w/Rotten_Flesh) |
</details>

<details>
<summary> Fishing Rods </summary>

Just like any other fishing rod you can fish for loot drops with them, but in the [Agrarian's Workbench](https://github.com/GenMode/Minecraft/wiki/Agriculture-Expanded/#blocks) you can craft more rods with varying durability.

**Notes:**
- The Obsidan Fishing Rod cannot be crafted
- All fishing rods can have bait attatched to them by Shift+Casting with a bait item in your offhand

| Stone | Iron | Gold | Diamond | Netherite | Obsidian |
| :-: | :-: | :-: | :-: | :-: | :-: |
| ![](https://i.imgur.com/Ku4pMCo.png) <br>[Durability](https://minecraft.wiki/w/Durability): `142`</br> | ![](https://i.imgur.com/s0kv9AC.png) <br>[Durability](https://minecraft.wiki/w/Durability): `271`</br>  | ![](https://i.imgur.com/Mkfq6rj.png) <br>[Durability](https://minecraft.wiki/w/Durability): `35`</br> | ![](https://i.imgur.com/y0PJBRc.png) <br>[Durability](https://minecraft.wiki/w/Durability): `1693`</br> | ![](https://i.imgur.com/5ABdIPl.png) <br>[Durability](https://minecraft.wiki/w/Durability): `2203`</br> | ![](https://i.imgur.com/TzUKr9f.png) <br>[Durability](https://minecraft.wiki/w/Durability): `N/A`</br> |
</details>

<details>
<summary> Loot Chests </summary>

Loot chests can sometimes be fished up when fishing. Use right-click to get loot

| Obtainable | Unobtainable |
| :-: | :-: |
| [![](https://i.imgur.com/f1rjfcw.png "Note in a Bottle")]() ![](https://i.imgur.com/s7jIjV5.png "Wooden Loot Chest") ![](https://i.imgur.com/0Zf71kD.png "Stone Loot Chest") ![](https://i.imgur.com/WmsFSWc.png "Iron Loot Chest") ![](https://i.imgur.com/hU42xmN.png "Golden Loot Chest") ![](https://i.imgur.com/wIytTT1.png "Diamond Loot Chest") ![](https://i.imgur.com/6zwB6r2.png "Netherite Loot Chest") ![](https://i.imgur.com/vmnDcXc.png "Ancient Box") ![](https://i.imgur.com/ha72poz.png "Dungeon Crate") ![](https://i.imgur.com/d80IQJW.png "Ice Box") ![](https://i.imgur.com/37daemV.png "Jungle Crate") ![](https://i.imgur.com/OBYsStF.png "Music Box") ![](https://i.imgur.com/TeZVpYq.png "Raider's Chest") ![](https://i.imgur.com/yuqhjBL.png "Captain's Chest") ![](https://i.imgur.com/JpUePGf.png "Clay Box") ![](https://i.imgur.com/iUAs4ZZ.png "Sandstone Crate") ![](https://i.imgur.com/8kS3J6u.png "Stronghold Crate") ![](https://i.imgur.com/iUAs4ZZ.png "Sandstone Crate") ![](https://i.imgur.com/yGJ60Ay.png "Prismarine Crate") | ![](https://i.imgur.com/L5x0fFM.png "Basalt Cask") ![](https://i.imgur.com/OceRSDv.png "Endstone Crate") ![](https://i.imgur.com/cgjMpvJ.png "Nether Brick Cask") |
</details>

<details>
<summary> Manuals </summary>

Crafted in the [Agrarian's Workbench](https://github.com/GenMode/Minecraft/wiki/Agriculture-Expanded/#blocks), manuals are used primarily for relevant information. They are activated on right-click and can be toggled on/off in the settings.

| Angler's Manual | Botanist's Manual | Rancher's Manual|
| :-: | :-: | :-: |
| ![](https://i.imgur.com/9HWjQ5v.png) <br>Gives info about fishing loot. Has cycleable modes between "Fish", "Treasure" and "Junk". Can also be used on the Fishing Cages</br> | ![](https://i.imgur.com/p1zj5Ls.png) <br>TBA</br> | ![](https://i.imgur.com/UePQsQW.png)  <br>Displays the genetics of breedable mobs as well as important stats such as health, age, and mutation rate. Also shows important information when used on beehives/bee_nests as well</br> |
</details>



<br></br>
<br></br>
# Settings & Commands

<details close>
<summary> Options </summary>

| Pack Update | Command | Description |
| :-: | :- | :- |
| `v1.0.0+` | /function gamerule:agriculture_expanded/use_templates {`set`:"<`true\|false`>"} | Toggles if the smithing table uses templates for trimming custom items |
| `v1.0.0+` | /function gamerule:agriculture_expanded/change_breeding {`set`:"<`true\|false`>"} | Toggles all breeding changes made by the datapack |
| `v1.0.0+` | /function gamerule:agriculture_expanded/april_fools_gene {`set`:"<`true\|false`>"} | An easter egg from an old datapack of mine. Gives wolves nonsense stats |
| `v1.0.0+` | /function gamerule:agriculture_expanded/change_fishing {`set`:"<`true\|false`>"} | Toggles all fishing changes made by the datapack |
| `v1.0.0+` | /function gamerule:agriculture_expanded/fishing_hazards {`set`:"<`true\|false`>"} | Toggles whether hazards can be fished up by players |
| `v1.0.0+` | /function gamerule:agriculture_expanded/force_biome {`set`:"<`vanilla\|none\|caves\|deserts`>"} | Sets all fishing loot to one loot table `(mainly for development purposes)` |
</details>
</details>

<details open>
<summary> Uninstall </summary>

| Pack Update | Command |
| :-: | :- |
| `v1.0.0+` | /function uninstall:agriculture_expanded |
</details>



<br></br>
<br></br>
# History

<details>
<summary> [Expand] </summary>

| Version ID | Release Date | Changelog |
| :-: | :-: | :- |
| `1.20_v1.0.0` | `TBA` | TBA |
</details>



<br></br>
<br></br>
# Gallery

| Promotional Images |
| :-: |
| [![](https://i.imgur.com/xYqJG59.png "Drafts of Manual Textures")](https://i.imgur.com/Guoj1RJ.png) [![](https://i.imgur.com/w44nq48.png "Smelting Stone")](https://i.imgur.com/eOtqr32.png) [![](https://i.imgur.com/PFhHBe0.png "Agrarian's Workbench")](https://i.imgur.com/iz2Smo8.png) [![](https://i.imgur.com/D2VE8HY.jpeg "Rancher's Manual Feedback")](https://i.imgur.com/FCl0Hej.jpg) [![](https://i.imgur.com/20A7PHs.jpeg "Diamond Fishing Rod on a Smithing Table")](https://i.imgur.com/qzJRUcG.jpg) [![](https://i.imgur.com/9CKr336.png "Beehive info given when using a Rancher's Manual")](https://i.imgur.com/mOw6IBl.png) [![](https://i.imgur.com/gMaFh93.png "Loot Chests")](https://i.imgur.com/HZHCpfi.png) |

| Screenshots |
| :-: |
| `TBA` |



<br></br>
<br></br>