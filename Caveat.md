# About
*Welcome to the Caveat wiki*
| Caveat |
| :-: |
| [![](https://i.imgur.com/vZCjV6U.png "Title card for Caveat")](https://i.imgur.com/xLJJvWr.png) <br></br><br>**Edition:** [Java Edition](https://minecraft.wiki/w/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Type:** [Datapack](https://minecraft.wiki/w/Data_Pack)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Release Date:** `Jan 9th 2021`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Latest Update:** [v0.9](https://modrinth.com/datapack/FMLlwNZj/version/LsIP25vW)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Versions:**</br> <br>[1.17](https://minecraft.wiki/w/Java_Edition_1.17) - [1.20](https://minecraft.wiki/w/Java_Edition_1.20)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Dependencies:**</br> <br>[![](https://i.imgur.com/3Fb8NMv.png "Data API")](https://github.com/GenMode/Minecraft/wiki/Data-API)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Downloads:**</br><br>• [Modrinth](https://modrinth.com/project/FMLlwNZj)</br><br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-mob-tweaks/)</br> |

There are a lot of things that don't make sense in minecraft. So this adds some options for better mob mechanics to the game.

| Included |
| :-: |
| TBA |



<br></br>
<br></br>
# Features

### Developer Support

<details>
<summary> Commands </summary>

Stores commands that can be accessed by the `command_book`

Notes:
- `function` parameter is run with player inputs numbered in sequence order `(ex. "/tell hello" -> "$say $(1)" -> "hello")` as well as player UUID `(ex. "/tell" -> "$say $(UUID)" -> "UUID")`
- if `max_inputs` value is set, empty values are passed through as `"*null"`

| MC Version | DP Update | Storage | Path | Description |
| :-: | :-: | :-: | :- | :- |
| `1.20.2+` | `v1.1.0+` | caveat:store | commands[{`...`}] | Sets command that can be accessed by the `command_book` <br></br><br>Can use the following parameters:</br><br>`function: "..." (optional)`, `id: "..."`, `max_inputs: ... (optional)`, `perm_lvl: ... (optional)`, `run_command: "..." (optional)`|
</details>


<br></br>
### Entities

<details>
<summary> Mob AI </summary>

**Interactions:**

| MC Version | DP Update | Entity | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.0.0+` | Any | Can be renamed "Silent" to give it the `Silent: true` tag |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/ZeZSpS4.png "Shulker")](https://www.minecraft.wiki/w/Shulker) | Can be [dyed](https://minecraft.wiki/w/Dye) in a similar fashion to [Sheep](https://minecraft.wiki/w/Sheep) and can be reverted using a [Water Bucket](https://minecraft.wiki/w/Water_Bucket) or [Water Potion](https://minecraft.wiki/w/Water_Bottle) |
</details>

<details>
<summary> Mob Converting </summary>

| MC Version | DP Update | Entity | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/cCyEs2E.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/SuhGpnU.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) [![](https://i.imgur.com/AXlngI0.png "#Skeletons")](https://minecraft.wiki/w/Skeleton_(disambiguation)) | Becomes a [Zombie](https://minecraft.wiki/w/Zombie) when struck by [Lightning](https://minecraft.wiki/w/Lightning) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/CXkO7ar.png "Endermite")](https://www.minecraft.wiki/w/Endermite) | Becomes a [Shulker](https://www.minecraft.wiki/w/Shulker) when burrowing into [Purpur Blocks](https://minecraft.wiki/w/Purpur_Block) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/RVbZZHm.png "Guardian")](https://www.minecraft.wiki/w/Guardian) | Can be converted into an [Elder Guardian](https://minecraft.wiki/w/Elder_Guardian) using a [Heart of the Sea](https://minecraft.wiki/w/Heart_of_the_Sea) while it is under the effect of [Weakness](https://minecraft.wiki/w/Weakness) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/83KxYCq.png "Skeleton Horse")](https://minecraft.wiki/w/Skeleton_Horse) | Becomes a [Zombie Horse](https://minecraft.wiki/w/Zombie_Horse) when struck by [Lightning](https://minecraft.wiki/w/Lightning) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/8aaTfgV.png "Zoglin")](https://www.minecraft.wiki/w/Zoglin) | Can be cured into a normal [Hoglin](https://minecraft.wiki/w/Hoglin) using a [Golden Apple](https://minecraft.wiki/w/Golden_Apple) while it is under the effect of [Weakness](https://minecraft.wiki/w/Weakness) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/UhzcKyM.png "Zombie Horse")](https://www.minecraft.wiki/w/Zombie_Horse) | Can be cured into a normal [Horse](https://minecraft.wiki/w/Horse) using a [Golden Apple](https://minecraft.wiki/w/Golden_Apple) while it is under the effect of [Weakness](https://minecraft.wiki/w/Weakness) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/2aUzoCl.png "Zombified Piglin")](https://www.minecraft.wiki/w/Zombified_Piglin) | Can be cured into a normal [Piglin](https://minecraft.wiki/w/Piglin) or [Piglin](https://minecraft.wiki/w/Piglin_Brute) using a [Golden Apple](https://minecraft.wiki/w/Golden_Apple) while it is under the effect of [Weakness](https://minecraft.wiki/w/Weakness) |
</details>

<details>
<summary> Mob Spawning </summary>

| MC Version | DP Update | Entity | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/QOMtI4m.png "Blaze")](https://minecraft.wiki/w/Blaze) | Have a 2% chance to spawn in [The Nether](https://minecraft.wiki/w/The_Nether) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/CXkO7ar.png "Endermite")](https://www.minecraft.wiki/w/Endermite) | Have a 7% chance to spawn when an [Enderman](https://minecraft.wiki/w/Enderman) is killed |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/RVbZZHm.png "Guardian")](https://www.minecraft.wiki/w/Guardian) | Have a 1% chance to spawn in [Ocean](https://minecraft.wiki/w/Ocean) biomes |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/AXlngI0.png "Wither Skeleton")](https://minecraft.wiki/w/Wither_Skeleton) | Have a 10% chance to spawn in [The Nether](https://minecraft.wiki/w/The_Nether) |
</details>

<details>
<summary> Mob Drops </summary>

| Mob Type | Added Drops |
| :-: | :-: |
| [![](https://i.imgur.com/8zpRqNN.png "Bee")](https://minecraft.wiki/w/Bee) | [![](https://i.imgur.com/6h5d1HF.png "Honeycomb [v1.0.0+](chance: 1%)")](https://minecraft.wiki/w/Honeycomb) |
| [![](https://i.imgur.com/fcIHdq0.png "Creeper")](https://minecraft.wiki/w/Creeper) | [![](https://i.imgur.com/ivXPpST.png "Music Disc [v1.0.0+](if killed by Skeleton in an Ancient City)")](https://minecraft.wiki/w/Music_Disc_5)[![](https://i.imgur.com/FiXvcAP.png "Music Disc [v1.0.0+](if killed by Skeleton in a Trial Chamber)")](https://minecraft.wiki/w/Music_Disc_Creator)[![](https://i.imgur.com/Bkga3Wt.png "Music Disc [v1.0.0+](if killed by Skeleton in a Trial Chamber)")](https://minecraft.wiki/w/Music_Disc_Creator_Music_Box)[![](https://i.imgur.com/0DxhRji.png "Music Disc [v1.0.0+](if killed by Skeleton in a Stronghold)")](https://minecraft.wiki/w/Music_Disc_Otherside)[![](https://i.imgur.com/VweAMrT.png "Music Disc [v1.0.0+](if killed by Skeleton in a Bastion Remnant)")](https://minecraft.wiki/w/Music_Disc_Pigstep)[![](https://i.imgur.com/KpoN7Jw.png "Music Disc [v1.0.0+](if killed by Skeleton in a Trial Chamber)")](https://minecraft.wiki/w/Music_Disc_Precipice)[![](https://i.imgur.com/uHtLK9k.png "Music Disc [v1.0.0+](if killed by Skeleton in a Trial Ruin)")](https://minecraft.wiki/w/Music_Disc_Relic) |
| [![](https://i.imgur.com/CXkO7ar.png "Endermite")](https://www.minecraft.wiki/w/Endermite) | [![](https://i.imgur.com/FDOtLr5.png "Chorus Flower [v1.0.0+](count: 0 - 1)")](https://minecraft.wiki/w/Chorus_Flower)[![](https://i.imgur.com/h5wBFFQ.png "Chorus Fruit [v1.0.0+](count: 0 - 1, weight: 5)")](https://minecraft.wiki/w/Chorus_Fruit)[![](https://i.imgur.com/f9a6oF3.png "Ender Pearl [v1.0.0+](count: 0 - 1, weight: 10)")](https://minecraft.wiki/w/Ender_Pearl) |
</details>


<br></br>
### Items

<details>
<summary> Item AI </summary>

| MC Version | DP Update | Item | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/zA5zlh7.png "#Water_Potions")](https://www.minecraft.wiki/w/Water_Bottle)[![](https://i.imgur.com/4qO4xMe.png "#Water_Potions")](https://www.minecraft.wiki/w/Water_Bottle) | Fills [Cauldrons](https://minecraft.wiki/w/Cauldron), hardens [Concrete](https://minecraft.wiki/w/Concrete), cools [Lava](https://minecraft.wiki/w/Lava), and wets [Dirt](https://minecraft.wiki/w/Dirt) |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/0mpv93O.png "Glass Bottle")](https://www.minecraft.wiki/w/Glass_Bottle) | Can be used on an [Area Effect Cloud](https://minecraft.wiki/w/Lingering_Potion#Creating_area_effect_clouds) to reclaim it as a [Potion](https://minecraft.wiki/w/Potion) |
</details>

<details>
<summary> Item Effects </summary>

| MC Version | DP Update | Item | Description |
| :-: | :-: | :-: | :- |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/fyyZMba.png "Golden Carrot")](https://www.minecraft.wiki/w/Golden_Carrot) | Gives [Night Vision](https://minecraft.wiki/w/Night_Vision) for 5 seconds when consumed |
| `1.20.2+` | `v1.0.0+` | [![](https://i.imgur.com/JXR42ub.png "Fireproof Armor")](https://www.minecraft.wiki/w/Netherite_Armor)[![](https://i.imgur.com/nUaWEWZ.png "Fireproof Armor")](https://www.minecraft.wiki/w/Netherite_Armor)[![](https://i.imgur.com/5qZpIJ1.png "Fireproof Armor")](https://www.minecraft.wiki/w/Netherite_Armor)[![](https://i.imgur.com/g2d0KE2.png "Fireproof Armor")](https://www.minecraft.wiki/w/Netherite_Armor) | Gives [Fire Resistance](https://minecraft.wiki/w/Fire_Resistance) for 10 seconds when standing on a burning block while wearing a full set of [fireproof](https://minecraft.wiki/w/Data_component_format#damage_resistant) armor |
</details>



<br></br>
<br></br>
# Settings & Commands

<details>
<summary> Options </summary>

| Pack Version | Command | Description | Macro Arguments |
| :-: | :- | :- | :-: |
| `v0.0 to v0.9` | /function mob:settings | Toggles settings |
| `v1.0.0+` | function gamerule:caveat/`...` | Toggles settings <br></br><br>Uses the following parameters:</br><br>`item_effects`, `mob_ai`, `mob_conversion`, `mob_drops`, `mob_spawning`, `potion_ai`</br> | {`set`: "`<true\|false>`"} |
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
| `1.20_v1.0.0` | `TBA` | **MISC:**<br>Made compatible with [Developer Tools](https://github.com/GenMode/Minecraft/wiki/Data-API) version `0.2`</br> <br></br><br>**ENTITIES**:</br><br>Added `mob_silencing` and `Skeleton` zombifying</br><br>Removed `Chickens` dropping feathers, `Piglins` agroing when `Quartz` is mined, and Villagers following when holding a Block of Emerald</br><br>Reverted `Goat`, `Llama`, `Phantom`, `Pig`, `Turtle`, and `Witch` drop loot back to normal</br><br>Updated `Shulker` dyeing and `Skeleton` zombifying</br><br>Updated `Bee`, `Creeper`, and `Endermite` drop loot</br> <br></br><br>**ITEMS:**</br><br>Added `Golden Carrots` giving night vision when consumed</br><br>Removed `Glow Berries` giving night_vision when consumed</br><br>Updated `Netherite Armor`: fire resistance effect now lasts 10sec</br> |
</details>



<br></br>
<br></br>
# Gallery

| Legacy (Entity Tweaks) |
| :-: |
| [![](https://i.imgur.com/bsmFHR6.png "Shulker dyed red")](https://i.imgur.com/VKNwOTy.png) [![](https://i.imgur.com/dRvAjsR.png "Chicken dropping a feather")](https://i.imgur.com/SXwdfGu.png) [![](https://i.imgur.com/tSlLzXx.png "Netherite armor set boost")](https://i.imgur.com/IV1q42X.png) [![](https://i.imgur.com/x0PDJHm.png "A potion being captured")](https://i.imgur.com/nZOQ9U4.png) |

| Screenshots |
| :-: |
| |



<br></br>
<br></br>