# About
*Welcome to the Vesture wiki*

| Vesture |
| :-: |
| [![](https://i.imgur.com/ioWwbJs.png "Title card for Vesture")](https://i.imgur.com/c1UPWmf.png) <br></br> <br>**Edition:** [Java Edition](https://minecraft.wiki/w/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Type:** [Datapack](https://minecraft.wiki/w/Data_Pack), [Mod](https://minecraft.wiki/w/Mods)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Release Date:** `Jan 27, 2024`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Latest Update:** [v1.2.0](https://modrinth.com/project/L45eoNGD/version/1.2.0)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Versions:**</br> <br>[1.17](https://minecraft.wiki/w/Java_Edition_1.17) - [1.21](https://minecraft.wiki/w/Java_Edition_1.21)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Dependencies:**</br><br>[![](https://i.imgur.com/uIbgx5p.png "Gen Assets")](https://github.com/GenMode/Minecraft/wiki/Gen-Assets) [![](https://i.imgur.com/3Fb8NMv.png "Data API")](https://github.com/GenMode/Minecraft/wiki/Data-API)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Downloads:**</br><br>• [Curseforge](https://curseforge.com/minecraft/mc-mods/vesture)</br><br>• [Modrinth](https://modrinth.com/project/L45eoNGD)</br><br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-villager-hats/)</br><br>• [Smithed](https://smithed.net/packs/villager_hats)</br> |

An overhaul of the severely lacking cosmetic system in Minecraft. Adds new equipment and mob drops to help better customize your playthrough. 



<br></br>
<br></br>
# Features
### Developer Support

<details>
<summary> Custom Recipes </summary>

| MC Version | DP Update | Storage | Path | Description |
| :-: | :-: | :-: | :- | :- |
| `1.20.5` | `v1.0.0 to v1.2.0` | wardrobe:store | recipes[{`...`}] | List of recipe data used for the [jeweling](https://github.com/GenMode/Minecraft/wiki/Vesture#recipes)/[sewing](https://github.com/GenMode/Minecraft/wiki/Vesture#recipes) recipe system <br></br><br>Can use the following parameters:</br><br>`cost: {id: "...", name: "..."} (optional)`, `display: {font: "...", hover: [#TEXT_JSON], score: #, value: "..."}`, `ingredients: [{..., Slot: #b}]`, `output: {..., id: "..."}`, `predicate: "..." (optional)`, `type: "wardrobe:<jeweling\|sewing>"`</br> |
| `1.20.5+` | `v1.3.0+` | vesture:store | recipes[{`...`}] | List of recipe data used for the [jeweling](https://github.com/GenMode/Minecraft/wiki/Vesture#recipes)/[sewing](https://github.com/GenMode/Minecraft/wiki/Vesture#recipes) recipe system <br></br><br>Can use the following parameters:</br><br>`cost: {id: "...", name: "..."} (optional)`, `display: {font: "...", hover: [#TEXT_JSON], score: #, value: "..."}`, `ingredients: [{..., Slot: #b}]`, `output: {..., id: "..."}`, `predicate: "..." (optional)`, `type: "vesture:<jeweling\|sewing>"`</br> |
</details>

<br></br>
### Entities

<details>
<summary> Mob Drops </summary>

Mob `death_loot_tables` been modified updates `v1.1.0+`

| Mob Type | Added Drops | Chance | Details |
| :-: | :-: | :- | :- |
| [![](https://i.imgur.com/7lH7tXt.png "Husk")](https://www.minecraft.wiki/w/Husk) | [![](https://i.imgur.com/b49WDnk.png "Tattered Cap (dyed)")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | 1% | |
| [![](https://i.imgur.com/SuhGpnU.png "Stray")](https://www.minecraft.wiki/w/Stray) | [![](https://i.imgur.com/bkCSg7g.png "Torn Cap (dyed)")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | 1% | |
| [![](https://i.imgur.com/fwttlyX.png "Zombie Villager")](https://www.minecraft.wiki/w/Zombie_Villager) | [![](https://i.imgur.com/q7qjWkE.png "Armorer's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/2PaCYqJ.png "Butcher's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/WCvbwTo.png "Cartographer's Monocle")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/FqGlhpy.png "Desert Hat (dyed)")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/nsAN1tv.png "Farmer's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/iqlaVyf.png "Fisherman's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/pM7lip4.png "Fletcher's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/fPQlmgO.png "Librarian's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/mSLNC7c.png "Savanna Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/IeJ7Ojr.png "Shepherd's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/QUNi0Vg.png "Snow Hat (dyed)")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/nbXGj7B.png "Swamp Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) [![](https://i.imgur.com/qtvshKT.png "Weaponsmith's Eye Patch")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | 1% | Drops depend on [type and profession](https://minecraft.wiki/w/Villager#Professions) |
| [![](https://i.imgur.com/4RAWi3Z.png "Witch")](https://www.minecraft.wiki/w/Witch) | [![](https://i.imgur.com/OLwdkHn.png "Witch's Hat [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | 5% | |
</details>

<details>
<summary> Fancy Mobs </summary>

From update `v1.3.0` and onward mobs will have a `1%` chance to spawn with randomly pooled clothing

| Mobs | Head Pool | Chest Pool | Legs Pool | Feet Pool |
| :-: | :-: | :-: | :-: | :-: |
| [![](https://i.imgur.com/POgBPgD.png "Drowned")](https://www.minecraft.wiki/w/Drowned) [![](https://i.imgur.com/7lH7tXt.png "Husk")](https://www.minecraft.wiki/w/Husk) [![](https://i.imgur.com/8b6IHbr.png "Skeleton")](https://www.minecraft.wiki/w/Skeleton) [![](https://i.imgur.com/SuhGpnU.png "Stray")](https://www.minecraft.wiki/w/Stray) [![](https://i.imgur.com/HZLQuKG.png "Zombie")](https://www.minecraft.wiki/w/Zombie) | [![](https://i.imgur.com/HPtSMaF.png "Bandana")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/Iuw4ipV.png "Baseball Cap")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/9YCwdfh.png "Beanie")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/5I14BAP.png "Boater Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/591BVzg.png "Bonnet")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/8GFgjpe.png "Bowler Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/bdHWgtZ.png "Drama Mask")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/ZWEG1DJ.png "Engineer's Cap")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/kV7qUpv.png "Facemask")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/Ki4h6kA.png "Flat Cap")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/USeKUGd.png "Hood")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/GqhqKcl.png "Leather Chestplate")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/9oQneKq.png "Leather Leggings")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/DBgGYr3.png "Leather Boots")](https://minecraft.wiki/w/Armor) |
| [![](https://i.imgur.com/aVVXyuE.png "Piglin")](https://www.minecraft.wiki/w/Piglin) [![](https://i.imgur.com/DcWpLdo.png "Piglin Brute")](https://www.minecraft.wiki/w/Piglin_Brute) [![](https://i.imgur.com/2aUzoCl.png "Zombified Piglin")](https://www.minecraft.wiki/w/Zombified_Piglin) | | [![](https://i.imgur.com/GqhqKcl.png "Leather Chestplate")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/9oQneKq.png "Leather Leggings")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/DBgGYr3.png "Leather Boots")](https://minecraft.wiki/w/Armor) |
</details>

<details>
<summary> Villager Trades </summary>

| Item Set | Cost | Profession/Type | Level |
| :-: | :-: | :-: | :- |
| [![](https://i.imgur.com/q7qjWkE.png "Armorer's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Armorer](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/2PaCYqJ.png "Butcher's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Butcher](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/WCvbwTo.png "Cartographer's Monocle")](https://github.com/GenMode/Minecraft/wikiVesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Cartographer](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/FqGlhpy.png "Desert Hat (dyeable)")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x10 | [Desert](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/nsAN1tv.png "Farmer's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Farmer](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/iqlaVyf.png "Fisherman's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Fisherman](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/pM7lip4.png "Fletcher's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Fletcher](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/fPQlmgO.png "Librarian's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Librarian](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/mSLNC7c.png "Savanna Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x10 | [Savanna](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/IeJ7Ojr.png "Shepherd's Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Shepherd](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/QUNi0Vg.png "Snow Hat (dyeable)")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x10 | [Snow](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/nbXGj7B.png "Swamp Hat")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x10 | [Swamp](https://minecraft.wiki/w/Villager#Professions) | 5 |
| [![](https://i.imgur.com/8rqIBXy.png "Wandering Trader's Hood")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x20 | [Wandering Trader](https://minecraft.wiki/w/Wandering_Trader) | 5 |
| [![](https://i.imgur.com/qtvshKT.png "Weaponsmith's Eye Patch")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/QGdPDYV.png "Emerald")](https://minecraft.wiki/w/Emerald)x15 | [Weaponsmith](https://minecraft.wiki/w/Villager#Professions) | 5 |

</details>

<br></br>
### Items
<details open>
<summary> List </summary>

| | Items |
| :- | :-: |
| Head | [![](https://i.imgur.com/q7qjWkE.png "Armorer's Hat")](https://i.imgur.com/c9NC2gj.png)[![](https://i.imgur.com/lSRpeK3.png "Armorer's Hat (on head)")](https://i.imgur.com/FMdkTZt.png), [![](https://i.imgur.com/7pEChTy.png "Aviator Cap (dyeable)")](https://i.imgur.com/6c9qMG5.png)[![](https://i.imgur.com/ltv0BKc.png "Aviator Cap (dyeable, on head)")](https://i.imgur.com/FJnDPA6.png), [![](https://i.imgur.com/HPtSMaF.png "Bandana (dyeable)")](https://i.imgur.com/JUUv7c8.png)[![](https://i.imgur.com/ecsvteh.png "Bandana (dyeable, on head)")](https://i.imgur.com/dOyI1cp.png), [![](https://i.imgur.com/Iuw4ipV.png "Baseball Cap (dyeable)")](https://i.imgur.com/Lg3feWM.png)[![](https://i.imgur.com/UdPp5Fw.png "Baseball Cap (oh head, dyeable)")](https://i.imgur.com/hzXradm.png), [![](https://i.imgur.com/9YCwdfh.png "Beanie (dyeable)")](https://i.imgur.com/jMYVXFi.png)[![](https://i.imgur.com/yvk6hL3.png "Beanie (dyeable, on head)")](https://i.imgur.com/EGn4J1S.png), [![](https://i.imgur.com/5I14BAP.png "Boater Hat (dyeable)")](https://i.imgur.com/dbGGhMk.png)[![](https://i.imgur.com/2yiNrCH.png "Boater Hat (dyeable, on head)")](https://i.imgur.com/n9nud7q.png), [![](https://i.imgur.com/591BVzg.png "Bonnet (dyeable)")](https://i.imgur.com/ws52QjG.png)[![](https://i.imgur.com/UVz9aib.png "Bonnet (dyeable, on head)")](https://i.imgur.com/o7Y6HIB.png), [![](https://i.imgur.com/8GFgjpe.png "Bowler Hat (dyeable)")](https://i.imgur.com/2LfaDcc.png)[![](https://i.imgur.com/DiVMW9v.png "Bowler Hat (dyeable, on head)")](https://i.imgur.com/9WP3BAj.png), [![](https://i.imgur.com/2PaCYqJ.png "Butcher's Hat")](https://i.imgur.com/ZCShuBH.png)[![](https://i.imgur.com/Hv406WZ.png "Butcher's Hat (on head)")](https://i.imgur.com/gdMakNU.png), [![](https://i.imgur.com/WCvbwTo.png "Cartographer's Monocle")](https://i.imgur.com/hKUwklw.png)[![](https://i.imgur.com/H11Dbnz.png "Cartographer's Monocle (on head)")](https://i.imgur.com/geDaHBg.png), [![](https://i.imgur.com/PGioGUa.png "Circle Framed Glasses (dyeable)")](https://i.imgur.com/y5DY2iD.png)[![](https://i.imgur.com/v8Z1xWs.png "Circle Framed Glasses (dyeable, on head)")](https://i.imgur.com/CpZT7df.png), [![](https://i.imgur.com/LpVFSSu.png "Circle Framed Sunglasses")](https://i.imgur.com/HHINZyN.png)[![](https://i.imgur.com/qg2g9kx.png "Circle Framed Sunglasses (on head)")](https://i.imgur.com/L3qgd1y.png), [![](https://i.imgur.com/9WEJd5F.png "Conductor's Cap (dyeable)")](https://i.imgur.com/NaZRFet.png)[![](https://i.imgur.com/KALZCNt.png "Conductor's Cap (dyeable, on head)")](https://i.imgur.com/YdIZ2rM.png), [![](https://i.imgur.com/FqGlhpy.png "Desert Hat (dyeable)")](https://i.imgur.com/op0aECg.png)[![](https://i.imgur.com/ppfGhtr.png "Desert Hat (dyeable, on head)")](https://i.imgur.com/ppfGhtr.png), [![](https://i.imgur.com/bdHWgtZ.png "Drama Mask (dyeable)")](https://i.imgur.com/FFCMPdE.png)[![](https://i.imgur.com/iQLhwOW.png "Drama Mask (dyeable, on head)")](https://i.imgur.com/moTxHWk.png), [![](https://i.imgur.com/ZWEG1DJ.png "Engineer's Cap (dyeable)")](https://i.imgur.com/VshmLr0.png)[![](https://i.imgur.com/yyy5aHG.png "Engineer's Cap (dyeable, on head)")](https://i.imgur.com/PketgNg.png), [![](https://i.imgur.com/kV7qUpv.png "Facemask (dyeable)")](https://i.imgur.com/OWUUrI4.png)[![](https://i.imgur.com/ErXvQOG.png "Facemask (dyeable, on head)")](https://i.imgur.com/ihA7W82.png), [![](https://i.imgur.com/nsAN1tv.png "Farmer's Hat")](https://i.imgur.com/3agWtXe.png)[![](https://i.imgur.com/mFLTgbn.png "Farmer's Hat (on head)")](https://i.imgur.com/rSvGFQP.png), [![](https://i.imgur.com/iqlaVyf.png "Fisherman's Hat")](https://i.imgur.com/YWadi0m.png)[![](https://i.imgur.com/WAlVJWe.png "Fisherman's Hat (on head)")](https://i.imgur.com/jMyoqmZ.png), [![](https://i.imgur.com/Ki4h6kA.png "Flat Cap (dyeable)")](https://i.imgur.com/M2T3q2n.png)[![](https://i.imgur.com/p60RXck.png "Flat Cap (dyeable, on head)")](https://i.imgur.com/maxLPt8.png), [![](https://i.imgur.com/pM7lip4.png "Fletcher's Hat")](https://i.imgur.com/akKMxPU.png)[![](https://i.imgur.com/8O3GFaW.png "Fletcher's Hat (on head)")](https://i.imgur.com/zeodYzo.png), [![](https://i.imgur.com/0GlPxlK.png "Flower Crown")](https://i.imgur.com/iZdicUU.png)[![](https://i.imgur.com/YXyM0uX.png "Flower Crown (on head)")](https://i.imgur.com/CvmOf9C.png), [![](https://i.imgur.com/HFASAiG.png "Flower Pin")](https://i.imgur.com/7DvE0xr.png)[![](https://i.imgur.com/NW41ErV.png "Flower Pin (on head)")](https://i.imgur.com/Ddnn8pq.png), [![](https://i.imgur.com/Rvq3b3q.png "Framed Glasses (dyeable)")](https://i.imgur.com/sChXKo9.png)[![](https://i.imgur.com/xkbeXdE.png "Framed Glasses (dyeable, on head)")](https://i.imgur.com/fU3lBTa.png), [![](https://i.imgur.com/M4EQKj3.png "Framed Sunglasses")](https://i.imgur.com/a4VR8bj.png)[![](https://i.imgur.com/0qLH2zu.png "Framed Sunglasses (on head)")](https://i.imgur.com/ykMTb15.png), [![](https://i.imgur.com/r0SfymX.png "Glasses (dyeable)")](https://i.imgur.com/Ejnwn3H.png)[![](https://i.imgur.com/tm7ecJB.png "Glasses (dyeable, on head)")](https://i.imgur.com/Gg2FND6.png), [![](https://i.imgur.com/pe3rb11.png "Ghost Hat (dyeable)")](https://i.imgur.com/GrjMXkQ.png)[![](https://i.imgur.com/LSVTCn7.png "Ghost Hat (dyeable, on head)")](https://i.imgur.com/j2jWmE4.png), [![](https://i.imgur.com/VCjyQli.png "Goggles (dyeable)")](https://i.imgur.com/h4Cy2D6.png)[![](https://i.imgur.com/95e9Rfh.png "Goggles (dyeable, on head)")](https://i.imgur.com/Zm4rnXF.png), [![](https://i.imgur.com/cuw4Qu0.png "Hair Bow (dyeable)")](https://i.imgur.com/2RKJPLF.png)[![](https://i.imgur.com/dH00zB0.png "Hair Bow (dyeable, on head)")](https://i.imgur.com/fCGqS9Q.png), [![](https://i.imgur.com/vaYndhB.png "Hair Clip")](https://i.imgur.com/Uq6LC92.png)[![](https://i.imgur.com/n2VQyAv.png "Hair Clip (on head)")](https://i.imgur.com/fo8hNjV.png), [![](https://i.imgur.com/i1ziwk5.png "Halo")](https://i.imgur.com/JyiVkVJ.png)[![](https://i.imgur.com/bvuMFG7.png "Halo (on head)")](https://i.imgur.com/czReQfE.png), [![](https://i.imgur.com/2wonTVP.png "Headset (dyeable)")](https://i.imgur.com/5h5MRFe.png)[![](https://i.imgur.com/K6tUfv6.png "Headset (dyeable, on head)")](https://i.imgur.com/sWTPuqt.png), [![](https://i.imgur.com/USeKUGd.png "Hood (dyeable)")](https://i.imgur.com/vyUi2pO.png)[![](https://i.imgur.com/C8tjfim.png "Hood (dyeable, on head)")](https://i.imgur.com/6OAQfl9.png), [![](https://i.imgur.com/mk7T6Is.png "Jester Hat (dyeable)")](https://i.imgur.com/ZO3U9wh.png)[![](https://i.imgur.com/aRqFiVe.png "Jester Hat (dyeable, on head)")](https://i.imgur.com/PeQzPNo.png), [![](https://i.imgur.com/fPQlmgO.png "Librarian's Hat")](https://i.imgur.com/vEuTSkK.png)[![](https://i.imgur.com/HUxNBcm.png "Librarian's Hat (on head)")](https://i.imgur.com/4YRJfUp.png), [![](https://i.imgur.com/L9FXax5.png "Phrygian Cap (dyeable)")](https://i.imgur.com/IpUi52a.png)[![](https://i.imgur.com/vceo6UQ.png "Phrygian Cap (dyeable, on head)")](https://i.imgur.com/HPnQmfr.png), [![](https://i.imgur.com/eyx4uPb.png "Ribbons (dyeable)")](https://i.imgur.com/UE2Gr6T.png)[![](https://i.imgur.com/vro9Y9t.png "Ribbons (dyeable, on head)")](https://i.imgur.com/TMUaPnP.png), [![](https://i.imgur.com/mSLNC7c.png "Savanna Hat")](https://i.imgur.com/vMtWv5g.png)[![](https://i.imgur.com/ASPqpHT.png "Savanna Hat (on head)")](https://i.imgur.com/jkcstDv.png), [![](https://i.imgur.com/IeJ7Ojr.png "Shepherd's Hat")](https://i.imgur.com/0W3aeic.png)[![](https://i.imgur.com/6F8CQU9.png "Shepherd's Hat (on head)")](https://i.imgur.com/Zyri8if.png), [![](https://i.imgur.com/YTn4FuV.png "Sleeping Mask (dyeable)")](https://i.imgur.com/P3vQmOh.png)[![](https://i.imgur.com/QuaNKy4.png "Sleeping Mask (dyeable, on head)")](https://i.imgur.com/CTklaiz.png), [![](https://i.imgur.com/QUNi0Vg.png "Snow Hat (dyeable)")](https://i.imgur.com/et6vvLY.png)[![](https://i.imgur.com/d3PN7ED.png "Snow Hat (dyeable, on head)")](https://i.imgur.com/A0PF4vm.png), [![](https://i.imgur.com/tr7cdYG.png "Sun Hat (dyeable)")](https://i.imgur.com/vuxb0qD.png)[![](https://i.imgur.com/2QjzGyC.png "Sun Hat (dyeable, on head)")](https://i.imgur.com/DzbX9WW.png), [![](https://i.imgur.com/PZRf35t.png "Sunglasses")](https://i.imgur.com/W9qOmOA.png)[![](https://i.imgur.com/dtV6QND.png "Sunglasses (on head)")](https://i.imgur.com/zFMiaaI.png), [![](https://i.imgur.com/nbXGj7B.png "Swamp Hat")](https://i.imgur.com/1yhbq4m.png)[![](https://i.imgur.com/tMLpff5.png "Swamp Hat (on head)")](https://i.imgur.com/Et7M5HU.png), [![](https://i.imgur.com/b49WDnk.png "Tattered Cap (dyeable)")](https://i.imgur.com/3VAlVVH.png)[![](https://i.imgur.com/BvdFGnS.png "Tattered Cap (dyeable, on head)")](https://i.imgur.com/DzPQFtn.png), [![](https://i.imgur.com/IvckQJY.png "Thick Framed Glasses (dyeable)")](https://i.imgur.com/yiKJUZT.png)[![](https://i.imgur.com/jhIIPHj.png "Thick Framed Glasses (dyeable, on head)")](https://i.imgur.com/cifxSG7.png), [![](https://i.imgur.com/EOiT2QS.png "Thick Framed Sunglasses")](https://i.imgur.com/iE41baV.png)[![](https://i.imgur.com/xmFQuGy.png "Thick Framed Sunglasses (on head)")](https://i.imgur.com/W2oII7Y.png), [![](https://i.imgur.com/hQmyw5n.png "Thin Framed Glasses (dyeable)")](https://i.imgur.com/dwimFbg.png)[![](https://i.imgur.com/G1QbJGK.png "Thin Framed Glasses (dyeable, on head)")](https://i.imgur.com/fw7QuZS.png), [![](https://i.imgur.com/kwoqnFA.png "Thin Framed Sunglasses")](https://i.imgur.com/2LPvwbz.png)[![](https://i.imgur.com/n49Xq7X.png "Thin Framed Sunglasses (on head)")](https://i.imgur.com/5Oa4q27.png), [![](https://i.imgur.com/bRIVY99.png "Top Hat (dyeable)")](https://i.imgur.com/U69NZ1k.png)[![](https://i.imgur.com/r2ussdy.png "Top Hat (dyeable, on head)")](https://i.imgur.com/zcZEdCN.png), [![](https://i.imgur.com/bkCSg7g.png "Torn Cap (dyeable)")](https://i.imgur.com/7hfZlwT.png)[![](https://i.imgur.com/ut1dVlc.png "Torn Cap (dyeable, on head)")](https://i.imgur.com/keVZ9d9.png), [![](https://i.imgur.com/1qdAdh2.png "Visor (dyeable)")](https://i.imgur.com/3skiBFJ.png)[![](https://i.imgur.com/HDFrPOp.png "Visor (dyeable, on head)")](https://i.imgur.com/j3M4CQF.png), [![](https://i.imgur.com/8rqIBXy.png "Wandering Trader's Hood")](https://i.imgur.com/BPBzxSx.png)[![](https://i.imgur.com/8Mmzo1P.png "Wandering Trader's Hood (on head)")](https://i.imgur.com/0924QBU.png), [![](https://i.imgur.com/qtvshKT.png "Weaponsmith's Eye Patch")](https://i.imgur.com/Obmv02D.png)[![](https://i.imgur.com/wlTqIhE.png "Weaponsmith's Eye Patch (on head)")](https://i.imgur.com/ZZjaX1b.png), [![](https://i.imgur.com/OLwdkHn.png "Witch's Hat")](https://i.imgur.com/iF55rAK.png)[![](https://i.imgur.com/x5TvP4J.png "Witch's Hat (on head)")](https://i.imgur.com/4jXO2uI.png) |
| Chest | |
| Legs | |
| Feet | |
| Hand | |
| Other | [![](https://i.imgur.com/Tnm5vBB.png "Jeweling Hammer")](https://i.imgur.com/mFY4Tks.png) [![](https://i.imgur.com/WG2aPiD.png "Sewing Needle")](https://i.imgur.com/15SaG4Y.png) |
</details>

<br></br>
### Recipes

<details open>
<summary> Crafting </summary>

| Jeweling Hammer [v1.1.0+] | Sewing Needle [v1.0.0+] |
| :-: | :-: |
| [![](https://i.imgur.com/vc6LC2d.png "Jeweling Hammer recipe [v1.1.0+]")](https://i.imgur.com/iTczMho.png) | [![](https://i.imgur.com/UJVqzlf.png "Sewing Needle recipe [v1.0.0+]")](https://i.imgur.com/IE3M83m.png) |
</details>

<details>
<summary> Jeweling </summary>

To sew place a [jeweling hammer](https://github.com/GenMode/Minecraft/wiki/Vesture#items) on top of a [smithing table](https://minecraft.wiki/w/Smithing_Table) along with ingredients for the item you want. Then `sneak`+`interact` to select the desired output.

| Output | Recipe | Cost | Details |
| :-: | :-: | :-: | :- |
| [![](https://i.imgur.com/LpVFSSu.png "Circle Framed Sunglasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/M4EQKj3.png "Framed Sunglasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/PZRf35t.png "Sunglasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/EOiT2QS.png "Thick Framed Sunglasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/kwoqnFA.png "Thin Framed Sunglasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/mAjngPV.png "Amethyst Shard")](https://minecraft.wiki/w/Amethyst_Shard) + [![](https://i.imgur.com/mAjngPV.png "Amethyst Shard")](https://minecraft.wiki/w/Amethyst_Shard) | | |
| [![](https://i.imgur.com/r0SfymX.png "Glasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/2AybPWA.png "#glass_panes")](https://minecraft.wiki/w/Glass_Pane) + [![](https://i.imgur.com/2AybPWA.png "#glass_panes")](https://minecraft.wiki/w/Glass_Pane) | | |
| [![](https://i.imgur.com/PGioGUa.png "Circle Framed Glasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/Rvq3b3q.png "Framed Glasses [V1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/VCjyQli.png "Goggles [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/IvckQJY.png "Thick Framed Glasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/hQmyw5n.png "Thin Framed Glasses [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/r0SfymX.png "Glasses")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) + [![](https://i.imgur.com/rJU2pnB.png "#ingots")](https://minecraft.wiki/w/Ingot) or [![](https://i.imgur.com/HdaEyxQ.png "#glowstone_or_sea_lantern [v1.3.0+]")](https://minecraft.wiki/w/Light#Light-emitting_blocks) | | |
| [![](https://i.imgur.com/9WEJd5F.png "Conductor's Cap [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/vaYndhB.png "Hair Clip [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/i1ziwk5.png "Halo [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/mk7T6Is.png "Jester Hat [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) + [![](https://i.imgur.com/rJU2pnB.png "#ingots")](https://minecraft.wiki/w/Ingot) or [![](https://i.imgur.com/HdaEyxQ.png "#glowstone_or_sea_lantern [v1.3.0+]")](https://minecraft.wiki/w/Light#Light-emitting_blocks) | | |
| `TBA` | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) + [![](https://i.imgur.com/3PDtWOE.png "#light_blocks [v1.3.0+]")](https://minecraft.wiki/w/Light#Light-emitting_blocks) | | |
</details>

<details>
<summary> Sewing </summary>

To sew place a [sewing needle](https://github.com/GenMode/Minecraft/wiki/Vesture#items) on top of a [smithing table (v1.0.0+)](https://minecraft.wiki/w/Smithing_Table) along with ingredients for the item you want. Then `sneak`+`interact` to select the desired output.

| Output | Recipe | Cost | Details |
| :-: | :-: | :-: | :- |
| [![](https://i.imgur.com/0GlPxlK.png "Flower Crown [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/HFASAiG.png "Flower Pin [v1.3.0+] (previously #flowers)")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) + [![](https://i.imgur.com/FvriZPa.png "#flowers")](https://minecraft.fandom.com/wiki/Flower) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) | |
| [![](https://i.imgur.com/HPtSMaF.png "Bandana [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/Iuw4ipV.png "Baseball Cap [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/9YCwdfh.png "Beanie [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/5I14BAP.png "Boater Hat [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/591BVzg.png "Bonnet [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/8GFgjpe.png "Bowler Hat [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/bdHWgtZ.png "Drama Mask [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/ZWEG1DJ.png "Engineer's Cap [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/kV7qUpv.png "Facemask [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/Ki4h6kA.png "Flat Cap [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/pe3rb11.png "Ghost Hat [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/cuw4Qu0.png "Hair Bow [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/2wonTVP.png "Headset [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/USeKUGd.png "Hood [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/L9FXax5.png "Phrygian Cap [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/eyx4uPb.png "Ribbons [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/YTn4FuV.png "Sleeping Mask [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/tr7cdYG.png "Sun Hat [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/b49WDnk.png "Tattered Cap [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/bRIVY99.png "Top Hat [v1.2.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/bkCSg7g.png "Torn Cap [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items)[![](https://i.imgur.com/1qdAdh2.png "Visor [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) | |
| [![](https://i.imgur.com/FqGlhpy.png "Desert Hat [v1.0.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) |  In biome: [#minecraft:has_structure/village_desert](https://minecraft.wiki/w/Desert) |
| [![](https://i.imgur.com/QUNi0Vg.png "Snow Hat [v1.0.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) | In biome: [#minecraft:has_structure/village_snowy](https://minecraft.wiki/w/Snowy_Plains) |
| [![](https://i.imgur.com/HFASAiG.png "Flower Pin [v1.1.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap [v1.3.0+]")](https://minecraft.wiki/w/Armor) + [![](https://i.imgur.com/FvriZPa.png "#flowers")](https://minecraft.fandom.com/wiki/Flower) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) | |
| [![](https://i.imgur.com/7pEChTy.png "Aviator Cap [v1.3.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) + [![](https://i.imgur.com/VCjyQli.png "Goggles")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) | |
| [![](https://i.imgur.com/mSLNC7c.png "Savanna Hat [v1.0.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) + [![](https://i.imgur.com/fPSa05G.png "#leaves [v1.1.0+]")](https://minecraft.wiki/w/Leaves) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) | In biome: [#minecraft:has_structure/village_savanna](https://minecraft.wiki/w/Savanna) |
| [![](https://i.imgur.com/nbXGj7B.png "Swamp Hat [v1.0.0+]")](https://github.com/GenMode/Minecraft/wiki/Vesture#items) | [![](https://i.imgur.com/sD3dTTR.png "Leather Cap")](https://minecraft.wiki/w/Armor) + [![](https://i.imgur.com/eITK72d.png "Lily Pad")](https://minecraft.wiki/w/Lily_Pad) | [![](https://i.imgur.com/inyhqMX.png "String")](https://minecraft.wiki/w/String) | In biome: [#minecraft:has_structure/swamp_hut](https://minecraft.wiki/w/Swamp) |
</details>



<br></br>
<br></br>
# Settings & Commands

<details>
<summary> Options </summary>

| Pack Version | Command | Description | Macro Arguments |
| :-: | :- | :- | :-: |
| `v1.0.0 to v1.2.0` | function gamerule:wardrobe/`...` | Toggles settings <br></br><br>Uses the following parameters:</br><br>`cosmetics`, `jeweling`, `mob_drops`, `sewing`</br> | {`set`: "`<true\|false>`"} |
| `v1.3.0+` | function gamerule:vesture/`...` | Toggles settings <br></br><br>Uses the following parameters:</br><br>`cosmetics`, `fancy_mobs`, `jeweling`, `mob_drops`, `sewing`</br> | {`set`: "`<true\|false>`"} |
</details>

<details open>
<summary> Uninstall </summary>

| Pack Version | Command |
| :-: | :- |
| `v0.0.0 to v0.1.20` | /function uninstall:villager_hats |
| `v1.0.0 to v1.2.0` | /function uninstall:wardrobe |
| `v1.3.0+` | /function uninstall:vesture |
</details>



<br></br>
<br></br>
# History

<details>
<summary> [Expand] </summary>

| Version ID | Release Date | Changelog |
| :-: | :-: | :- |
| `1.20_v0.0.0` | `Jan-27th-2024`  | **MISC:**<br>Launched `"Gen's Villager Hats"`</br><br></br> <br>**ITEMS:**</br> <br>Added `Desert Hat` • added `Savanna Hat` • added `Snow Hat` • added `Swamp Hat` • added `Armorer's Hat` • added `Butcher's Hat` • added `Cartographer's Hat` • added `Farmer's Hat` • added `Fisherman's Hat` • added `Fletcher's Hat` • added `Librarian's Hat` • added `Shepherd's Hat` • added `Weaponsmith's Hat`</br> |
| `1.20_v0.0.1` | `Feb-26th-2024` | Misc `bug` fixes |
| `1.20_v0.1.0` | `May-15th-2024` | **MISC:**<br>Made `hat models` less "squished" lol • transferred assets</br> <br></br><br>**ITEMS:**</br><br>Added `Wandering Trader's Hat`</br><br>Updated `Cartographer's Hat` texture • updated `Librarian's Hat` texture • updated `Weaponsmith's Hat` texture</br> |
| `1.20_v0.1.1` | `May-18th-2024` | Made compatible with latest version of [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) |
| `1.20_v0.1.2` | `May-22nd-2024` | Fixed bug where `pack tooltip` displayed untranslated • fixed bug where only [villagers](https://minecraft.wiki/w/Villager) that spawn at `level 5` sell hats |
| `1.20_v0.1.3` | `May-23rd-2024` | Misc `fixes` |
| `1.20_v0.1.4` | `May-27-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.4.0` • fixed `bug` where `hats` stack under certain conditions |
| `1.20_v0.1.5` | `May-30th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.4.1` |
| `1.20_v0.1.6` | `Jun-20th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.0` |
| `1.20_v0.1.7` | `Jun-22nd-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.1` |
| `1.20_v0.1.8` | `Jun-27th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.2` |
| `1.20_v0.1.9` | `Jun-30th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.3` |
| `1.20_v0.1.10` | `Jul-3rd-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.4` |
| `1.20_v0.1.11` | `Jul-6th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.5` |
| `1.20_v0.1.12` | `Jul-10th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.5.6` |
| `1.21_v0.1.13` | `Jul-28th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.0` |
| `1.21_v0.1.14` | `Aug-4th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.1` |
| `1.21_v0.1.15` | `Aug-14th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.2` |
| `1.21_v0.1.16` | `Aug-20th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.6.3` |
| `1.21_v0.1.17` | `Nov-20th-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.7.1` • updated `assets` |
| `1.21_v0.1.18` | `Nov-22nd-2024` | Misc bug fixes |
| `1.21_v0.1.19` | `Dec-21st-2024` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.7.2` |
| `1.21_v0.1.20` | `Mar-3rd-2025` | Made compatible with [Data API](https://github.com/GenMode/Minecraft/wiki/Data-API) version `1.8.1` |
| `1.20_v1.0.0` | `Mar-28th-2025` | **MISC:**<br>Renamed to `"Wardrobe"`</br> <br></br><br>**ENTITIES:**</br><br>Updated `Villager Zombie` drop loot</br> <br></br><br>**ITEMS:**</br><br>Added `Sewing Needle`</br><br>Updated `Armorer's Hat` • updated `Butcher's Hat` • updated `Cartographer's Monicle` • updated `Desert Hat` • updated `Farmer's Hat` • updated `Fisherman's Hat` • updated `Fletcher's Hat` • updated `Librarian's Hat` • updated `Savanna Hat` • updated `Shepherd's Hat` • updated `Snow Hat` • updated `Swamp Hat` • updated `Wandering Trader's Hood` • updated `Weaponsmith's Eye Patch`</br> <br></br><br>**RECIPES:**</br><br>Added `Sewing Needle` recipe</br><br>Added `Desert Hat` to sewing • added `Savanna Hat` to sewing • added `Snow Hat` to sewing • added `Swamp Hat` to sewing</br> |
| `1.20_v1.1.0` | `May-5th-2025` | **BUGS:**<br>Fixed `recipes` only being available when cheats are enabled</br> <br></br><br>**ITEMS:**</br><br>Added `Bandana` • added `Baseball Cap` • added `Beanie` • added `Circle Framed Glasses` • added `Circle Framed Sunglasses` • added `Flower Crown` • added `Flower Pin` • added `Framed Glasses` • added `Framed Sunglasses` • added `Ghost Hat` • added `Glasses` • added `Hood` • added `Jeweling Hammer` • added `Sun Hat` • added `Sunglasses` • added `Tattered Cap` • added `Thick Framed Glasses` • added `Thick Framed Sunglasses` • added `Thin Framed Glasses` • added `Thin Framed Sunglasses` • added `Torn Cap` • added `Visor` • added `Witch's Hat`</br><br>Updated `Cartographer's Monocle` • updated `Desert Hat` • updated `Farmer's Hat` • updated `Fisherman's Hat` • updated `Fletcher's Hat` • updated `Librarian's Hat` • updated `Savanna Hat` • updated `Shepherd's Hat` • updated `Snow Hat` • updated `Swamp Hat` • updated `Wandering Trader's Hood`</br> <br></br><br>**RECIPES:**</br><br>Added `Jeweling Hammer` recipe</br><br>Added `Circle Framed Glasses` to jeweling • added `Circle Framed Sunglasses` to jeweling • added `Framed Glasses` to jeweling • added `Framed Sunglasses` to jeweling • added `Glasses` to jeweling • added `Sunglasses` to jeweling • added `Thick Framed Glasses` to jeweling • added `Thick Framed Sunglasses` to jeweling • added `Thin Framed Glasses` to jeweling • added `Thin Framed Sunglasses` to jeweling</br><br>Added `Bandana` to sewing • added `Baseball Cap` to sewing • added `Beanie` to sewing • added `Flower Crown` to sewing • added `Flower Pin` to sewing • added `Ghost Hat` to sewing • added `Hood` to sewing • added `Sun Hat` to sewing • added `Tattered Cap` to sewing • added `Torn Cap` to sewing • added `Visor` to sewing</br><br>Updated `Savanna Hat` recipe</br> |
| `1.20_v1.2.0` | `Jun-18th-2025` | **BUGS:**<br>Fixed `recipes` outputting results with mismatched recipe type • fixed `Spore Blossom` crowns/pins not producing `spores` when player takes damage</br> <br></br><br>**DATA:**</br><br>`Dye_color` now copies to the recipe result • recipe `selection timer` has been shortened from `5000t` to `1000t`</br> <br></br><br>**ITEMS:**</br><br>Added `Boater Hat` • added `Bonnet` • added `Bowler Hat` • added `Conductor's Cap` • added `Drama Mask` • added `Engineer's Cap` • added `Facemask` • added `Flat Cap` • added `Goggles` • added `Hair Bow` • added `Hair Clip` • added `Halo` • added `Headset` • added `Jester Hat` • added `Phrygian Cap` • added `Ribbons` • added `Sleeping Mask` • added `Top Hat`</br><br>Updated `Beanie` • updated `Circle Framed Glasses` • updated `Hood` • updated `Sun Hat` • updated `Thick Framed Glasses` • updated `Thick Framed Sunglasses`</br> <br></br><br>**RECIPES:**</br><br>Added `Conductors Cap` to jeweling • added `Goggles` to jeweling • added `Hair Clip` to jeweling • added `Halo` to jeweling • added `Jester Hat` to jeweling</br><br>Added `Boater Hat` to sewing • added `Bonnet` to sewing • added `Bowler Hat` to sewing • added `Drama Mask` to sewing • added `Engineer's Cap` to sewing • added `Facemask` to sewing • added `Flat Cap` to sewing • added `Hair Bow` to sewing • added `Headset` to sewing • added `Phrygian Cap` to sewing • added `Ribbons` to sewing • added `Sleeping Mask` to sewing • added `Top Hat` to sewing |
</details>



<br></br>
<br></br>
# Gallery

| Legacy (Villager Hats) |
| :-: |
| [![](https://i.imgur.com/VPSVetQ.png "A chest filled with hats")](https://i.imgur.com/pJ8l8pv.png) [![](https://i.imgur.com/U6YyqPB.png "Librarian hat in inventory")](https://i.imgur.com/uoB4jG2.png) [![](https://i.imgur.com/nmCOYnU.png "Villager trading a Fisherman's Hat")](https://i.imgur.com/EYgVyC1.png) [![](https://i.imgur.com/d8TQH3G.png "Wearing a Farmer's Hat")](https://i.imgur.com/Yar1nuW.png) [![](https://i.imgur.com/3Pybboh.png "A snow hat on an armor stand")](https://i.imgur.com/O9KEioF.png) |

| Promotional Images |
| :-: |
| [![](https://i.imgur.com/vBfZ0fJ.png "Flower pin showcase")](https://i.imgur.com/vBfZ0fJ.png) [![](https://i.imgur.com/RTybydS.png "A black sombrero")](https://i.imgur.com/gIRprpk.png) |

| Screenshots |
| :-: |
| [![](https://i.imgur.com/IGFTPK7.png "Villager profession hats")](https://i.imgur.com/cVT0D8a.png) [![](https://i.imgur.com/LYSMUj4.png "Flower Pins")](https://i.imgur.com/LYSMUj4.png) [![](https://i.imgur.com/E5vTOeY.png "Metal decorated hats")](https://i.imgur.com/zLEfCLH.png) [![](https://i.imgur.com/ItfDkTD.png "Crowns made of varying materials")](https://i.imgur.com/AYxqpjJ.png) |



<br></br>
<br></br>