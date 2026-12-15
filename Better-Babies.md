# About
*Welcome to the Better Babies wiki*

| Better Babies |
| :-: |
| [![](https://i.imgur.com/B81BBQ9.png "Title card for Better Babies datapack")](https://i.imgur.com/2vL5e8x.png)<br></br><br>**Edition:** [Java Edition](https://minecraft.wiki/w/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Type:** [Datapack](https://minecraft.wiki/w/Data_Pack), [Mod](https://minecraft.wiki/w/Mods)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Release Date:** `Jul 6, 2020`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Latest Update:** [v0.8.9](https://modrinth.com/project/W9qgAZfz/version/0.8.9)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Versions:**</br> <br>[1.20](https://minecraft.wiki/w/Java_Edition_1.20) - [26.1](https://minecraft.wiki/w/Java_Edition_26.1)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Dependencies:**</br><br>[![](https://i.imgur.com/uIbgx5p.png "Gen Assets")](https://github.com/GenMode/Minecraft/wiki/Gen-Assets) [![](https://i.imgur.com/3Fb8NMv.png "Data API")](https://github.com/GenMode/Minecraft/wiki/Data-API)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Downloads:**</br><br>• [Curseforge](https://curseforge.com/minecraft/mc-mods/better-babies)</br><br>• [Modrinth](https://modrinth.com/project/W9qgAZfz)</br><br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-better-babies-datapack/)</br><br>• [Smithed](https://smithed.net/packs/better_babies)</br> |

Alternative baby mobs for [Minecraft](https://minecraft.wiki/w/Minecraft)

<details>
<summary> Special Thanks </summary>

| Bug Reporting | Bug Testing |
| :-: | :-: |
| [![](https://i.imgur.com/DVEgLQz.jpg "Mofabet (github)")](https://github.com/Mofabet) | [![](https://i.imgur.com/uufKzgj.png "Sgordon4 (github)")](https://github.com/Sgordon4) |
</details>
<br>



<br></br>
<br></br>
# Features
### Developer Support
<details>
<summary> Custom Babies </summary>

Baby models are data driven meaning it's possible to make your own. To do so you need to make an [item_model](https://minecraft.wiki/w/Data_component_format#item_model) in accordance with the library's [custom entity](https://github.com/GenMode/Minecraft/wiki/Data-API#custom-development-support) format. After that just fill in the data in the storage provided

| MC Version | DP Update | Name | Path | Description |
| :-: | :-: | :-: | :- | :- |
| `1.21.4` | `v0.7.17 to v0.7.20` | better_babies:store | entities[{`...`}] | Sets data for an [entity's](https://minecraft.wiki/w/Entity) baby model <br></br><br>Can use the following parameters:</br><br>`default: {#MODEL_PARAMETERS}`, `id: "..."`, `toggle: <true\|false>`, `type: "#MOBTYPE"`, `variants: [{#MODEL_PARAMETERS}] (optional)`</br> <br></br><br>Model parameters:</br><br>`context: "#EXECUTE_PARAMETERS"`, `merge: {#MERGE_PARAMETERS}`, `model: "#ITEM_MODEL"`</br> <br></br><br>"Merge" parameters:</br><br>`animations: ["..."]`, `item: "..."`, `mobstates: {#MOBSTATE_TYPE: {animations: ["..."], model: "..."}}`, `model: "..."`, `name: "..."`, `Tags: ["..."]`, `track_color: <true\|false>`, `transformation: {...}`</br> <br></br><br>Mobstate types:</br><br>`angry`, `begging`, `brown`, `default`, `tame`</br> |
| `1.21.5` | `v0.7.21` | better_babies:store | entities[{`...`}] | Sets data for an [entity's](https://minecraft.wiki/w/Entity) baby model <br></br><br>Can use the following parameters:</br><br>`default: {#MODEL_PARAMETERS}`, `id: "..."`, `toggle: <true\|false>`, `type: "#MOBTYPE"`, `variants: [{#MODEL_PARAMETERS}] (optional)`</br> <br></br><br>Model parameters:</br><br>`context: "#EXECUTE_PARAMETERS"`, `merge: {#MERGE_PARAMETERS}`, `model: "#ITEM_MODEL"`</br> <br></br><br>"Merge" parameters:</br><br>`animate: 'true'`, `item: "..."`, `model: "..."`, `name: "..."`, `states: {...}`, `Tags: ["..."]`, `track_color: <true\|false>`, `transformation: {...}`</br> |
| `1.21.5+` | `v0.7.22+` | better_babies:store | entities[{`...`}] | Sets data for an [entity's](https://minecraft.wiki/w/Entity) baby model <br></br><br>Can use the following parameters:</br><br>`default: {#MODEL_PARAMETERS}`, `id: "..."`, `toggle: <true\|false>`, `type: "#MOBTYPE"`, `variants: [{#MODEL_PARAMETERS}] (optional)`</br> <br></br><br>Model parameters:</br><br>`context: "#EXECUTE_PARAMETERS"`, `merge: {#MERGE_PARAMETERS}`, `model: "#ITEM_MODEL"`</br> <br></br><br>"Merge" parameters:</br><br>`animate: 'true'`, `item: "..."`, `model: "..."`, `name: "..."`, `states: {...}`, `Tags: ["..."]`, `track: ["<color\|variant\|type>"]`, `transformation: {...}`</br> |
</details>

<br></br>
### Entities
*List of modified babies*
| Temperment | Mob |
| :-: | :-: |
| `Passive` | [![](https://i.imgur.com/tu7LUf0.png "Cat")](https://minecraft.wiki/w/Cat)[![](https://i.imgur.com/TUVzIXb.png "Chicken")](https://minecraft.wiki/w/Chicken) [![](https://i.imgur.com/mdzM4fO.png "Cow")](https://minecraft.wiki/w/Cow) [![](https://i.imgur.com/RvTf0k0.png "Fox")](https://minecraft.wiki/w/Fox) [![](https://i.imgur.com/wgm1Tip.png "Mooshroom")](https://minecraft.wiki/w/Mooshroom) [![](https://i.imgur.com/heFWf3Y.png "Pig")](https://minecraft.wiki/w/Pig) [![](https://i.imgur.com/XEoJ8eZ.png "Sheep")](https://minecraft.wiki/w/Sheep) [![](https://i.imgur.com/Iv5IJtq.png "Turtle")](https://minecraft.wiki/w/Turtle) |
| `Neutral` | [![](https://i.imgur.com/Xc8yLtJ.png "Bee")](https://minecraft.wiki/w/Bee) [![](https://i.imgur.com/dHwVXfN.png "Goat")](https://minecraft.wiki/w/Goat) [![](https://i.imgur.com/dTpVttN.png "Llama")](https://minecraft.wiki/w/Llama) [![](https://i.imgur.com/B5JZnv9.png "Wolf")](https://minecraft.wiki/w/Wolf) |



<br></br>
<br></br>
# Settings & Commands

<details>
<summary> Options </summary>

| Pack Update | Command | Description | Macro Arguments |
| :-: | :- | :- | :- |
| `v0.6` | /function gen_baby:settings | Summons `settings book` | |
| `v0.6.1 to v0.6.2` | /function settings:better_babies | Summons `settings book` | |
| `v0.7.0 to v0.7.16` | /function gamerule:better_babies/baby_`<mob>` | Toggles a `baby mob`'s model | {`set: "<true\|false>"`} |
| `v0.7.17+` | `/function gamerule:better_babies` | Toggles a `baby mob`'s model | {`set: "<true\|false>"`, `type: "baby_<mob>"`} |
</details>

<details open>
<summary> Uninstall </summary>

| Pack Update | Command |
| :-: | :- |
| `v0.6+` | /function uninstall:better_babies |
</details>



<br></br>
<br></br>
# History

<details>
<summary> [Expand] </summary>

| Version ID | Release Date | Changelog |
| :-: | :-: | :- |
| `1.16_v0.0` | `Jul-6th-2020` | Added baby [bees](https://minecraft.wiki/w/Bee), [chickens](https://minecraft.wiki/w/Chicken), [cows](https://minecraft.wiki/w/Cow), [pigs](https://minecraft.wiki/w/Pig), [sheeps](https://minecraft.wiki/w/Sheep) |
| `1.16_v0.1` | `Feb-20th-2021` | Added moving and hurt animations to models |
| `1.16_v0.2` | `Jul-17th-2021` | Added baby [llamas](https://minecraft.wiki/w/Llama) and trader llamas |
| `1.17_v0.3` | `Jun-11th-2022` | Added baby [Mooshroom](https://minecraft.wiki/w/Mooshroom) |
| `1.18_v0.4` | `Jan-30th-2023` | Added baby [Goat](https://minecraft.wiki/w/Goat) and updated baby [Mooshroom](https://minecraft.wiki/w/Mooshroom) |
| `1.19_v0.5` | `Apr-10th-2023` | Added death animations, added baby [Sheep](https://minecraft.wiki/w/Sheep), fixed MANY bugs |
| `1.20_v0.6` | `Jun-19th-2023` | Now requires [Dev Resources](https://github.com/GenMode/Minecraft/wiki/Data-API), added baby [Wolf](https://minecraft.wiki/w/Wolf), added petting |
| `1.20_v0.6.1` | `Dec-6th-2023` | Misc `bug` fixes  |
| `1.20_v0.6.2` | `Jan-1st-2024` | Fixed `bug` where adult [bees](https://minecraft.wiki/w/Bee) sometimes won't fly |
| `1.20_v0.7.0` | `May-11th-2024` | **MISC:**<br>Made compatible with latest version of `Data API` • minor compatibility `bug` fixes • transfered `assets`</br> <br></br><br>**ENTITIES:**</br><br>Added `baby fox`</br><br>Updated `baby bee` (added angry state)</br> <br></br><br>**TAGS:**</br><br>Added the following to the `gen_baby:pets` tag: [cat, parrot] |
| `1.20_v0.7.1` | `May-26th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.4.0` |
| `1.20_v0.7.2` | `May-29th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.4.1` |
| `1.20_v0.7.3` | `Jun-19th-2024` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.0` • fixed bug where `wolves` stop moving when begging</br> <br></br><br>**ENTITIES:**</br><br>Updated [Wolf](https://minecraft.wiki/w/Wolf) variants</br> |
| `1.20_v0.7.4` | `Jun-21st-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.1` |
| `1.20_v0.7.5` | `Jun-26th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.2` |
| `1.20_v0.7.6` | `Jun-29th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.3` |
| `1.20_v0.7.7` | `Jul-2nd-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.4` |
| `1.20_v0.7.8` | `Jul-5th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.5` |
| `1.20_v0.7.9` | `Jul-9th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.6` |
| `1.21_v0.7.10` | `Jul-27-2024` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.0`</br> <br></br><br>**COMPATABILITY:**</br><br>Added compatability with `Jade`</br> <br></br><br>**ENTITY:**</br><br>Updated `baby_chicken`</br> |
| `1.21_v0.7.11` | `Aug-2nd-2024` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.1`</br> <br></br><br>**ENTITIES:**</br><br>Updated `baby_wolf` model</br> |
| `1.21_v0.7.12` | `Aug-10th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.2` |
| `1.21_v0.7.13` | `Aug-17th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.3` |
| `1.21_v0.7.14` | `Nov-15th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.7.1` |
| `1.21_v0.7.15` | `Dec-9th-2024` | Fixed `pack` advancement not displaying properly |
| `1.21_v0.7.16` | `Dec-13rd-2024` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.7.2`</br> <br></br><br>**PREDICATES:**</br><br>Added `trigger` predicate for petting action</br> |
| `1.21_v0.7.17` | `Mar-12th-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.1` • made `models` data driven |
| `1.21_v0.7.18` | `Apr-5th-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.2` |
| `1.21_v0.7.19` | `May-3rd-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.3` |
| `1.21_v0.7.20` | `May-10th-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.4` |
| `1.21_v0.7.21` | `May-24th-2025` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.5`</br> <br></br><br>**BUGS:**</br><br>Fixed `baby_mob` turning animations</br> <br></br><br>**DEVELOPER SUPPORT:**</br><br>Updated `custom_baby` data</br> <br></br><br>**ENTITIES:**</br><br>Updated `baby_cow` • updated `baby_pig` • updated `baby_sheep`</br> |
| `1.21_v0.7.22` | `Jul-21st-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.0` |
| `1.21_v0.7.23` | `Jul-26th-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.1` |
| `1.21_v0.7.24` | `Aug-4th-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.2` |
| `1.21_v0.8.0` | `Aug-6th-2025` | Added `Baby Cats` and `Baby Ocelots` |
| `1.21_v0.8.1` | `Oct-11th-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.3` |
| `1.21_v0.8.2` | `Nov-1st-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.4` |
| `1.21_v0.8.3` | `Dec-6th-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.5` |
| `1.21_v0.8.4` | `Jan-17th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.6` |
| `1.21_v0.8.5` | `Feb-7th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.9.7` |
| `1.21_v0.8.6` | `Apr-11th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.0` |
| `26.1_v0.8.7` | `Apr-26th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.1` |
| `26.1_v0.8.8` | `Apr-30th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.2` |
| `26.1_v0.8.9` | `May-6th-2026` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.10.3` |
| `26.1_v1.8.10` | `TBA` | **MISC:**<br>Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version 1.10.4</br> <br></br><br>**ENTITIES:**</br><br>Removed `Petting`</br> |
</details>



<br></br>
<br></br>
# Gallery

| Promotional Images |
| :-: | 
| [![](https://i.imgur.com/SFWjoa0.png "The common act of dying a sheep")](https://i.imgur.com/ThHT32Z.png) [![](https://i.imgur.com/UEmGyhU.png "Babies in a barrel")](https://i.imgur.com/4tAdY4S.png) |

| Screenshots |
| :-: |
| [![](https://i.imgur.com/Z1EsZF6.png "Baby pigs in a carrot farm")](https://i.imgur.com/VYIuSCi.png) [![](https://i.imgur.com/FNlPdiz.png "Chicks in a pen")](https://i.imgur.com/eNAUhKI.png) [![](https://i.imgur.com/HEmRIzf.png "A family of cows")](https://i.imgur.com/ks7lrtK.png) [![](https://i.imgur.com/uVno9oy.png "A lamb and kid standing")](https://i.imgur.com/aKzXKbm.png) [![](https://i.imgur.com/kat7fYp.png "Bee grubs approaching a cornflower")](https://i.imgur.com/XWrqAnx.png) [![](https://i.imgur.com/6UHySEr.png "Turtle hatchlings in a pool")](https://i.imgur.com/vJwDH2V.png) [![](https://i.imgur.com/Svvlwm5.jpeg "Sheep Invasion")](https://i.imgur.com/oDqiljm.jpg) [![](https://i.imgur.com/sjdRC40.jpeg "Baby gathering")](https://i.imgur.com/C4nuUa6.jpg) [![](https://i.imgur.com/8Xmal8z.jpeg "Named baby mobs")](https://i.imgur.com/d5qjHCT.jpg) [![](https://i.imgur.com/antSALG.png "An army of kittens")](https://i.imgur.com/q71oqhI.png) |



<br></br>
<br></br>