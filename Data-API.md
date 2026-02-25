# About
*Welcome to the Data API wiki*

| Data API |
| :-: |
| [![](https://i.imgur.com/72Cmru1.png "Title card for Data API")](https://i.imgur.com/SJ2MbW1) <br></br><br>**Edition:** [Java Edition](https://minecraft.wiki/w/Java_Edition)</br>  <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Type:** [Datapack](https://minecraft.wiki/w/Data_Pack), [Mod](https://minecraft.wiki/w/Mods)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Release Date:** `June 6, 2023`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Latest Update:** [v1.9.7](https://modrinth.com/project/ZS3lIxKu/version/1.9.7)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Versions:**</br> <br>[1.16](https://minecraft.wiki/w/Java_Edition_1.16) - [1.21](https://minecraft.wiki/w/Java_Edition_1.21)</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Dependencies:**</br><br>`None`</br> <br>⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯</br><br>**Downloads:**</br> <br>• [CurseForge](https://curseforge.com/minecraft/mc-mods/data-api)</br><br>• [Modrinth](https://modrinth.com/project/ZS3lIxKu)</br><br>• [Planet Minecraft](https://www.planetminecraft.com/data-pack/gen-s-developer-resources/)</br><br>• [Smithed](https://smithed.net/packs/data_api)</br> |

With this datapack I hope to improve [Minecraft](https://minecraft.wiki/w/Minecraft)'s severe lack of tools for developer use



<br></br>
<br></br>
# Features

### Developer Support

<details>
<summary> † Durability </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {`Durability`: {`...`}} | Sets custom tool [durability](https://minecraft.wiki/w/Durability) <br></br><br>Can use the following parameters:</br> <br>`BaseDbt: ... (optional)`, `Dbt: ...`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`CustomDurabilityData`: {`...`}}} | Sets custom tool [durability](https://minecraft.wiki/w/Durability) <br></br><br>Can use the following parameters:</br> <br>`base_durability: ... (optional)`, `durability: ...`</br> |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:max_damage": ...` |
</details>

<details>
<summary> † Enchantments </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.4` | `v0.0 to v1.4.1` | {data: {`Enchantments`: [{`...`}]}} | Copies data to [enchantments](https://minecraft.wiki/w/Enchanting) tag to fix clearing of invalid enchantments <br></br><br>Can use the following parameters:</br><br>`{id: "..."}`, `{lvl: ...}`, `{Name: '{...}'}` |
| `1.20.5 to 1.20.6` | `BROKEN` | REMOVED | `"minecraft:enchantments": {...}` no longer stores invalid data |
| `1.21+` | `VANILLA` | | Made obsolete by `custom enchantments` |
</details>

<details>
<summary> † Equipment </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`CustomArmorColor`: `...`}} | Copies to color [nbt tag](https://minecraft.wiki/w/Command_NBT_tags) when item enters player's inventory |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`custom_armor_color`: `...`}} | Copies to `dyed_color` [component](https://minecraft.wiki/w/Data_component_format) when item enters player's inventory |
| `1.21 to 1.21.1` | `v1.6.0 to v1.6.3` | {"minecraft:custom_data": {`custom_armor_data`: {color: `...`}}} | Copies to `dyed_color` [component](https://minecraft.wiki/w/Data_component_format) when item enters player's inventory |
| `1.17 to 1.20.4` | `v0.2 to 1.4.1` | {data: {`CustomHatData`: {hat_`<on\|off>`: {`...`}}}} | Sets data for an [item](https://minecraft.wiki/w/Item) when `on/off` a player's head <br></br><br>Can use the following parameters:</br><br>`{id: "..."}` & `{CustomModelData: ...}` |
| `1.20.5 to 1.21.1` | `v0.5.0 to v1.6.3` | {"minecraft:custom_data": {`custom_hat_data`: {hat_`<on\|off>`: {`...`}}}} | Sets data for an [item](https://minecraft.wiki/w/Item) when `on/off` a player's head <br></br><br>Can use the following parameters:</br><br>`{id: "..."}` & `{custom_model_data: ...}`  |
| `1.21.2+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:item_model": "..."` |
</details>

<details>
<summary> † GUIs </summary>

Requires a [Barrel](https://minecraft.wiki/w/Barrel) and a [Marker](https://minecraft.wiki/w/Marker) in the same location
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1664710065658511362 "Datapack Gen (Twitter)")
- As of Data API update `1.5.2` the same tools can also be used on [players](https://minecraft.wiki/w/Player) or `minecraft:markers` riding [Chest Minecarts](https://minecraft.wiki/w/Minecart_with_Chest) too
- As of Data API update `1.6.3` [Chest Boats](https://minecraft.wiki/w/Boat_with_Chest) are now supported as well
- as of Data API update `1.8.0` this feature was removed

**Scores: (run as Marker)**
| MC Version | DP Update | Objective | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | dev.GUI | `-1` initializes a [gui](https://minecraft.wiki/w/Inventory) page with the items inside <br>`0` sets GUI to an "Editing..." page</br> <br>`1..9` swaps to designated page</br> |
| `1.20.2+` | `v1.3.0+` | gui.Page | `-1` initializes a [gui](https://minecraft.wiki/w/Inventory) page with the items inside <br>`0` sets GUI to an "Editing..." page</br> <br>`1..` swaps to designated page</br> |
| `1.17 to 1.20.2` | `v0.2` | dev.GUIbutton | Is activated when a player interacts with a `GUI: "button"` <br>The score corresponds to the slot the button [item](https://minecraft.wiki/w/Item) was in</br> |
| `1.20.2+` | `v1.3.0+` | gui.Button | Is activated when a player interacts with a `gui: "button"` <br>The score corresponds to the slot the button [item](https://minecraft.wiki/w/Item) was in</br> |
| `1.21.4+` | `REMOVED` | | Was too complex to keep up with |

**NBT Tags:**
| MC Version | DP Update | Item NBT Tag | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {`GUI`: `...`}} | Marks an item as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`"button"`, `true` |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`gui`: `...`}} | Marks an item as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`"button"`, `true` |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`gui`: `...`}} | Marks the an as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`"button"`, `true` |
| `1.21 to 1.21.2` | `v1.6.0 to v1.7.1` | {"minecraft:custom_data": {`gui`: {`...`}}} | Marks the an as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`button: true`, `entity_data: {...}`, `function: "..."`, `loot: "..."`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `run_command: "..."`, `summon: "..."` |
| `1.21.3+` | `v1.7.2+` | {"minecraft:custom_data": {`gui`: {`...`}}} | Marks the an as a "[gui](https://minecraft.wiki/w/Inventory)" item that cannot be taken by the player <br></br><br>Can use the following parameters:</br><br>`button: true`, `entity_data: {...}`, `function: "..."`, `loot: "..."`, `on_target: true`, `particle: "..."`, `run_command: "..."`, `sound: "..."`, `summon: "..."` |
| `1.21.4+` | `REMOVED` | | Was too complex to keep up with |

| MC Version | DP Update | Marker NBT Tag | Description |
| :-: | :-: | :-: | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {`GUI`: [{`...`}]}} | Specifies data for [gui](https://minecraft.wiki/w/Inventory) <br></br><br>Can use the following parameters:</br> <br>`page: 1..9 (REQUIRED!!!)`, `ItemCount: ... (REQUIRED!!!)`, `Items: [...]`, `CustomName`, `ConvertData: true`, `DefaultHome: true`, `KeepItems: true`, `ReturnItems: true`, `StoreItems: true` |
| `1.20.2 to 1.20.6` | `v1.3.0 to v1.5.6` | {data: {`GUI`: {Pages: [{`...`}]}}}| Specifies data for [gui](https://minecraft.wiki/w/Inventory) <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `CustomName`, `convert_data: true`, `default_home: true (barrel exclusive)`, `keep_items: true`, `return_items: true (barrel exclusive)`, `store_items: true` |
| `1.21+` | `v1.6.0+` | {data: {`gui`: {pages: [{`...`}]}}}| Specifies data for [gui](https://minecraft.wiki/w/Inventory) <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `CustomName`, `convert_data: true`, `default_home: true (barrel exclusive)`, `keep_items: true`, `return_items: true (barrel exclusive)`, `store_items: true` |
| `1.21.4+` | `REMOVED` | | Was too complex to keep up with |

| MC Version | DP Update | Name | Path | Description |
| :-: | :-: | :-: | :-: | :- |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data:store | PlayerGUI[{UUID: `$(UUID)`}].Pages: [{`...`}] | Specifies data for a player [gui](https://minecraft.wiki/w/Inventory)  <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `convert_data: true`, `keep_items: true`, `store_items: true` |
| `1.21+` | `v1.6.0+` | data_api:store | player_gui[{uuid: `$(UUID)`}].pages: [{`...`}] | Specifies data for a player [gui](https://minecraft.wiki/w/Inventory)  <br></br><br>Can use the following parameters:</br> <br>`page: 1.. (REQUIRED!!!)`, `Items: [...]`, `convert_data: true`, `keep_items: true`, `store_items: true` |
| `1.21.4+` | `REMOVED` | | | Was too complex to keep up with |

**Functions: (run as/at Marker)**
| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored items  | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored items | |
| `1.20.5` | `v1.5.0 to v1.5.1` | data_api:run/blocks/containers/gui/commands/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored items | |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data_api:run/containers/commands/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored items | |
| `1.21+` | `v1.6.0` | data_api:container/commands/`drop_items` | Clears all [gui](https://minecraft.wiki/w/Inventory) pages and drops stored items | |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/pages/`remove`/page_... | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {`page: 1..`} |
| `1.20.5` | `v1.5.0 to v1.5.1` | data_api:run/blocks/containers/custom_gui/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {`page: 1..`} |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data_api:run/containers/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {`page: 1..`} |
| `1.21+` | `v1.6.0+` | data_api:container/commands/`remove_page` | Remove specified [gui](https://minecraft.wiki/w/Inventory) page | {page: `1..`} |
| `1.17 to 1.20.2` | `v0.2` | dev:run/blocks/containers/gui/pages/set_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`to_convert_nbt/page_...`, `as_home/page_...`, `to_keep_items/page_...`, `to_return_items/page_...`, `as_storage/page_...`  | |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/blocks/containers/gui/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data`, `default_home`, `keep_items`, `return_items`, `store_items` | {`page: 1..`} |
| `1.20.5` | `v1.5.0 to v1.5.1` | data_api:run/blocks/containers/custom_gui/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data`, `default_home`, `keep_items`, `return_items`, `store_items | {`page: 1..`} |
| `1.20.5 to 1.20.6` | `v1.5.2 to v1.5.6` | data_api:run/containers/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data (barrel & minecart exclusive)`, `default_home (barrel exclusive)`, `keep_items`, `return_items (barrel exclusive)`, `store_items` | {`page: 1..`} |
| `1.21+` | `v1.6.0+` | data_api:container/commands/toggle_`...` | Specifies a [page](https://minecraft.wiki/w/Inventory) to run a task <br></br><br>Can use the following parameters:</br> <br>`convert_data (barrel & minecart exclusive)`, `default_home (barrel exclusive)`, `keep_items`, `return_items (barrel exclusive)`, `store_items` | {`page: 1..`} |
| `1.21.4+` | `REMOVED` | | Was too complex to keep up with | |
</details>

<details>
<summary> Mobs </summary>

Uses an invisible entity as a `base mob` and another entity to `display` a [model](https://minecraft.wiki/w/Model) with `custom_model_data`
- Using a [Name Tag](https://minecraft.wiki/w/Name_Tag) on a custom [mob](https://minecraft.wiki/w/Mob) will display the name on the model as well
- In `v0.1 to 0.2` the base mob and the display mob ([armor_stand](https://minecraft.wiki/w/Armor_Stand)) need equal scores on the objectives: `dev.MobUUID` & `dev.MobUUID2`
- In `v1.8.0 to v1.8.4` the names are saved under `strings: [...]`, and the number values are saved under `floats: [...]`
- In `v1.8.5+` data is now stored in `{"minecraft:custom_data": {model: {...}}}` and `"minecraft:custom_model_data": {flags: [...]}` is used to specify death animation frames
- In `v1.9.0+` `"minecraft:custom_model_data": {strings: ["..."]}` is used to specify state, variant, and type

| MC Version | DP Update | "minecraft:custom_data" | Description |
| :-: | :-: | :- | :- |
| `1.21.5+` | `v1.8.5+` | {`model`: {`...`: `<true\|false>`}} | Sets flags based on `vehicle` data for `item_models` to detect <br>Provides the following data:</br><br>`crouching`, `dead`, `hurt`, `moving`, `on_ground`, `scared`, `sitting`, `sleeping` |

<br></br>

<details>
<summary> Legacy </summary>

**Animations:**

Due to the new `item_model` component, this system has been reworked to be simpler. Now all you need is the models specified by name under `custom_entity_data.animations[...]` and they'll switch to `custom_model_data` overrides automatically

| MC Version | DP Update | Model | CustomModelData ID |
| :-: | :-: | :- | :- |
| `1.21.2+` | `v1.7.0+` | "fallback" | Removes `custom_model_data` component  |
| `1.21.2+` | `v1.7.0+` | "hurt" | 1 |
| `1.21.2+` | `v1.7.0+` | "death_1", "death_2", "death_3", "death_4" | 2, 3, 4, 5 `(frames in order)` |
| `1.21.2+` | `v1.7.0+` | "standing" | 6 |
| `1.21.2+` | `v1.7.0+` | "moving" | 7 |
| `1.21.2+` | `v1.7.0+` | "flying" | 8 |
| `1.21.2+` | `v1.7.0+` | "sitting" | 9 |
| `1.21.2+` | `v1.7.0+` | "crouching" | 10 |
| `1.21.2+` | `v1.7.0+` | "sleeping" | 11 |

*List of model animation names and their corresponding custom model IDs*

<details>
<summary> Advanced </summary>

| MC Version | DP Update | NBT Tag | Description | Display Entity |
| :-: | :-: | :-: | :- | :-: |
| `1.16 to 1.20.2` | `v0.1 to v0.2` | {ArmorItems: [{}, {}, {}, {tag: {data: {`CustomEntityData`: {`...`}}}}]} | Designates item data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`death: [{Frame: <1-4>b, ...}]`, `hurt: {...}`, `sitting: {...}`, `standing: {...}`, `walking: {...}`</br> | armor_stand |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {item: {tag: {data: {`CustomEntityData`: {animations: [{`...`}]}}}}} | Designates item data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item: {...}`, `model: "crouching"`, `model: "dead", frames: [{item: {...}, frame: <0-20>}]}`, `model: "fallback"`, `model: "hurt"`, `model: "moving"`, `model: "sitting"`, `model: "sleeping"`, `model: "standing"` </br> | item_display |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {item: {components: {"minecraft:custom_data": {`custom_entity_data`: {animations: [{`...`}]}}}}} | Designates item data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item: {...}`, `model: "crouching"`, `model: "dead", frames: [{item: {...}, frame: <0-20>}]}`, `model: "fallback"`, `model: "hurt"`, `model: "moving"`, `model: "sitting"`, `model: "sleeping"`, `model: "standing"` </br> | item_display |
| `1.21+` | `v1.6.0+` | {item: {components: {"minecraft:custom_data": {`custom_entity_data`: {animations: [{`...`}]}}}}} | Designates item data for [model](https://minecraft.wiki/w/Model) states that are swapped to <br></br><br>Can use the following parameters:</br> <br>`item: {...}`, `model: "crouching"`, `model: "dead", frames: [{item: {...}, frame: <0-20>}]}`, `model: "fallback"`, `model: "flying"`, `model: "hurt"`, `model: "moving"`, `model: "sitting"`, `model: "sleeping"`, `model: "standing"` </br> | item_display |
</details>
</details>

**NBT Tags:**

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2+` | `v1.3.0` | {data: {`CustomEntityData`: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [{...}]`, `CustomBucketData: {...}` |
| `1.20.2 to 1.20.4` | `v1.3.1 to v1.4.1` | {data: {`CustomEntityData`: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [{...}]`, `CustomBucketData: {...}`, `track_color: true` |
| `1.20.5 to 1.21.1` | `v1.5.0 to v1.6.3` | {"minecraft:custom_data": {`custom_entity_data`: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [{...}]`, `custom_bucket_data: {...}`, `track_color: true` |
| `1.21.2 to 1.21.4` | `v1.7.0 to v1.8.4` | {"minecraft:custom_data": {`custom_entity_data`: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animations: [...]`, `bucket: {...}`, `track_color: true` |
| `1.21.5` | `v1.8.5` | {"minecraft:custom_data": {`custom_entity_data`: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animate: true`, `bucket: {...}`, `track_color: true` |
| `1.21.5+` | `v1.9.0+` | {"minecraft:custom_data": {`custom_entity_data`: {`...`}}} | Other [tags](https://minecraft.wiki/w/Command_NBT_tags) that give functionality to custom [mobs](https://minecraft.wiki/w/Mob) <br></br><br>Can use the following parameters:</br><br>`animate: true`, `bucket: {...}`, `track: ["color", "state", "variant", "type"]` |
</details>

<details>
<summary> † Music Discs </summary>

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`CustomRecordData`: {`...`}}} | Sets data for custom [music discs](https://minecraft.wiki/w/Music_Disc) <br></br><br>Can use the following parameters:</br> <br>`Name: '{...}'`, `play: " ..."`</br> |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`custom_record_data`: {`...`}}} | Sets data for custom [music discs](https://minecraft.wiki/w/Music_Disc) <br></br><br>Can use the following parameters:</br> <br>`Name: '{...}'`, `play: "..."`, `stop: "..." (disc's original sound)`</br> |
| `1.21+` | `VANILLA` | | Made obsolete by `minecraft:jukebox_playable: {...}` |
</details>

<details>
<summary> Smelting Outputs </summary>

Merges nbt to an item's smelting output. `(Note: items won't continue smelting unless they have a valid output)`
- [Click here for a video demonstration](https://twitter.com/DatapackGen/status/1751795617951879597)

| MC Version | DP Update | NBT Tag | Description | 
| :-: | :-: | :- | :- |
| `N/A` | `Demo Vid` | {data: {`smelt_data`: {item: {`...`}}}} | Merges item to output when [smelted](https://minecraft.wiki/w/Smelting)   |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`CustomSmeltData`: {`...`}}} | Merges data to output when [smelted](https://minecraft.wiki/w/Smelting) <br></br><br>Can use the following parameters:</br><br>`{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{id: "..."}`, `{loot: "..."}`, `{storage: "..."}`, `{nbt: "..."}`</br> |
| `1.20.5 to 1.21.3` | `v1.5.0 to v1.7.2` | {"minecraft:custom_data": {`custom_smelt_data`: {`...`}}} | Merges data to output when [smelted](https://minecraft.wiki/w/Smelting) <br></br><br>Can use the following parameters:</br><br>`{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{id: "..."}`, `{loot: "..."}`, `{storage: "..."}`, `{nbt: "..."}`</br> |
| `1.21.4+` | `v1.8.0+` | {"minecraft:custom_data": {`smelting_output`: {`...`}}} | Merges data to output when [smelted](https://minecraft.wiki/w/Smelting) <br></br><br>Can use the following parameters:</br><br>`{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{id: "..."}`, `{loot: "..."}`, `{storage: "..."}`, `{nbt: "..."}`</br> |
</details>


<br></br>
### Blocks

<details>
<summary> Block Entities </summary>

The following [blocks](https://minecraft.wiki/w/Block) can now be targeted using markers with associated nbt data

| MC Version | DP Update | Block | Important NBT Data <br>`v1.3.0+` |
| :-: | :-: | :-: | :-: |
| `1.20.2+` | `v1.3.0+` | [#Anvil](https://minecraft.wiki/w/Anvil) | `{data: {Items: [{...}]}}` |
| `1.17+` | `v0.2+` | [#Campfires](https://minecraft.wiki/w/Campfire) | `{data: {Items: [{...}]}}` |
| `1.17+` | `v0.2+` | [Cauldrons](https://minecraft.wiki/w/Cauldron)  | |
| `1.20.2+` | `v1.3.0+` | [Chiseled Bookshelf](https://minecraft.wiki/w/Chiseled_Bookshelf) | |
| `1.20.2+` | `v1.3.0+` | [Composter](https://minecraft.wiki/w/Composter) | `{data: {output: {...}}}` |
| `1.17+` | `v0.2+` | [Crafting Table](https://minecraft.wiki/w/Crafting_Table) | |
| `1.20.2+` | `v1.3.0+` | [Enchanting Table](https://minecraft.wiki/w/Enchanting_Table) | `{data: {Items: [{...}]}}` |
| `1.17+` | `v0.2+` | [Fletching Table](https://minecraft.wiki/w/Fletching_Table) | `{data: {Items: [{...}]}}` |
| `1.17+` | `v0.2+` | [#Furnaces](https://minecraft.wiki/w/Furnace) | `{data: {RecipeUsed: {}}}` |
| `1.20.2+` | `v1.3.0+` | [Jukebox](https://minecraft.wiki/w/Jukebox) | |
| `1.21+` | `v1.6.0+` | [Loom](https://minecraft.wiki/w/Loom) | `{data: {Items: [{...}]}}` |
| `1.17+` | `v0.2+` | [Smithing Table](https://minecraft.wiki/w/Smithing_Table) | `{data: {Items: [{...}]}}` |
</details>


<br></br>
### Functions

<details>
<summary> † Attribute </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.20.2 to 1.20.6` | `v1.3.0 to v1.5.6` | data_api:run/commands/`attribute` | Sets an [attribute](https://minecraft.wiki/w/Attribute) that persists after death | {`name: "...`", `set: ...`} |
| `1.21+` | `VANILLA` | REMOVED | Made obsolete by `base` attributes being kept when respawning |
</details>

<details>
<summary> Calculate </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.20.2 to 1.20.6` | `v1.3.0 to v1.5.6+` | data_api:run/commands/calculate {args: {`...`}} | Calculates a `number` from `inputs`. Arguments are assumed to be `0` if not specified. <br></br><br>All inputs including the output can use the following parameters:</br> <br>`Integer ...`, `{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{score: {name: "...", objective: "..."}}`, `{nbt: "...", storage: "..."}`, `{min: ..., max: ...}` | {`input: ...`, `input2: ...`, `operation: <add\|subtract\|multiply\|divide\|square\|square_root>`, `output: ...`}</br> |
| `1.21` | `v1.6.0 to 1.6.2` | data_api:command/calculate {args: {`...`}} | Calculates a `number` from `inputs`. Arguments are assumed to be `0` if not specified. <br></br><br>All inputs including the output can use the following parameters:</br> <br>`Integer ...`, `{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{score: {name: "...", objective: "..."}}`, `{nbt: "...", storage: "..."}`, & `{min: ..., max: ...}` | {`input: ...`, `input2: ...`, `operation: <add\|subtract\|multiply\|divide\|square\|square_root\|range\|mean\|median\|mode>`, `output: ...`}</br> |
| `1.21.1 to 1.21.5` | `v1.6.3 to v1.8.5` | data_api:command/calculate {args: {`...`}} | Calculates a `number` from `inputs`. Arguments are assumed to be `0` if not specified. <br></br><br>All inputs including the output can use the following parameters:</br> <br>`Integer ...`, `{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{score: {name: "...", objective: "..."}}`, `{nbt: "...", storage: "..."}`, & `{min: ..., max: ...}` | {`input: ...`, `input2: ...`, `operation: <add\|subtract\|multiply\|divide\|square\|square_root\|range\|mean\|median\|mode>`, `output: ...`, `restricted_output: true`}</br> |
| `1.21.5+` | `v1.9.0+` | data_api:command/calculate {args: {`...`}} | Calculates a `number` from `inputs`. Arguments are assumed to be `0` if not specified <br></br><br>`#OPERATIONS` offers the following values:</br><br>`add`, `divide`, `mean`, `median`, `mode`, `multiply`, `range`, `square`, `square_root`, `subtract`</br> | {`inputs: [...]`, `operation: <#OPERATIONS>`, `output: ...`}</br> |
</details>

<details>
<summary> Command </summary>

Runs a command based on multiple contexts

Notes:
- On Container, On Inventory, & On Item adds temporary tags to help targeting: `item.target`, `item.user`

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.4` | `v1.8.0 to v1.8.4` | data_api:command/run_command/`...` | Runs specified [command](https://minecraft.wiki/w/Commands) <br></br><br>Offers the following options:</br><br>`at_world_floor`, `on_container`, `on_item`, `on_inventory`, `while`</br>| {`command: "..."`, `slot: "..."`, `target: "..."`, `type: "<block\|entity>"`} <br></br><br>at_world_floor -> {`command: "..."`}</br> <br></br><br>on_inventory -> {`command: "..."`}</br> <br></br><br>while -> {`command: "..."`, `context: "<execute context>"`}</br> |
| `1.21.5` | `v1.8.5` | data_api:command/run_command/`...` | Runs specified [command](https://minecraft.wiki/w/Commands) <br></br><br>Offers the following options:</br><br>`on_container`, `on_item`, `on_inventory`</br>| {`command: "..."`, `slot: "..."`, `target: "..."`, `type: "<block\|entity>"`} <br></br><br>on_inventory -> {`command: "..."`}</br> |
| `1.21.5 to 1.21.11` | `v1.9.0 to v1.9.7` | data_api:command/run_command/`...` | Runs specified [command](https://minecraft.wiki/w/Commands) <br></br><br>Offers the following options:</br><br>`as_ternary`, `from_array`, `from_pool`, `on_container`, `on_item`, `on_inventory`</br>| {`command: "..."`, `slot: "..."`, `target: "..."`, `type: "<block\|entity>"`} <br></br><br>as_ternary -> {`context: "<#/EXECUTE_CONTEXT>"`, `if: "..."`, `unless: "..."`}</br> <br></br><br>from_array -> {`commands: [<"..."\|{run_command: "..."}>]`}</br> <br></br><br>from_pool -> {`pool: ["..."]`}</br> <br></br><br>on_inventory -> {`command: "..."`}</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/run_command/`...` | Runs specified [command](https://minecraft.wiki/w/Commands) <br></br><br>Offers the following options:</br><br>`as_ternary`, `from_array`, `from_pool`, `if_array`, `on_container`, `on_item`, `on_inventory`</br>| {`command: "..."`, `slot: "..."`, `target: "..."`, `type: "<block\|entity>"`} <br></br><br>as_ternary -> {`condition: "<#/EXECUTE_CONTEXT>"`, `if: "..."`, `unless: "..."`}</br> <br></br><br>from_array -> {`commands: [<"..."\|{run_command: "..."}>]`}</br> <br></br><br>from_pool -> {`pool: ["..."]`}</br> <br></br><br>if_array -> {`command: "..."`, `conditions: ["<#/EXECUTE_CONTEXT>"]`}</br> <br></br><br>on_inventory -> {`command: "..."`}</br> |
</details>

<details>
<summary> Damage Item </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.4+` | `v1.8.0+` | data_api:command/`damage_item` | Applies specified [damage](https://minecraft.wiki/w/Durability) to an item <br></br><br>`#DAMAGE_ACTIONS` uses the following parameters:</br><br>`break: <\|true\|false\|force>`, `max_damage: ...`, `value: ...` | {`damage: {<#DAMAGE_ACTIONS>}`, `slot: "..."`, `target: "..."`, `type: "<block\|entity>"`} |
</details>

<details>
<summary> † Disable Feedback </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/`feedback_null` | Disable feedback text from a [function](https://minecraft.wiki/w/Function) (must be included in the code) |
| `1.20.2` | `v1.3.0 to v1.3.1` | data_api:run/commands/`feedback_null` | Disable feedback text from a [function](https://minecraft.wiki/w/Function) (must be included in the code) |
| `1.20.3+` | `BROKEN` | REMOVED | Feedback text now runs before `function` instead of after |
</details>

<details>
<summary> Drop All Items </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.4+` | `v1.8.0+` | data_api:command/`drop_items` | Removes data in an array and drops them as [items](https://minecraft.wiki/w/Item) | {`nbt: "..."`, `type: "<block\|entity\|storage>"`, `target: "..."`} |
</details>

<details>
<summary> Drop Item </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:run/commands/drop_item/`...` | Drops an [item](https://minecraft.wiki/w/Item) from a specified slot <br></br><br>Can use the following parameters:</br><br>`armor. ...`, `container. ...`, `weapon. ...` | |
| `1.20.2 to 1.20.6` | `v1.3.0 to v1.5.6` | data_api:run/commands/`drop_item` | Drops an [item](https://minecraft.wiki/w/Item) from a specified slot | {`slot: "<armor. ...\| container. ...\|weapon. ...>"`} |
| `1.21 to 1.21.4` | `v1.6.0 to v1.8.4` | data_api:command/`drop_item` | Drops an [item](https://minecraft.wiki/w/Item) from a specified slot | {`slot: "<armor. ...\|container. ...\|weapon. ...>"`} |
| `1.21 to 1.21.4` | `v1.6.0 to v1.8.4` | data_api:command/`drop_item` | Drops an [item](https://minecraft.wiki/w/Item) from a specified slot | {`pickup_delay: "<true\|false>"`, `slot: "<armor. ...\|container. ...\|weapon. ...>"`, `target: "..."`, `type: "..."`} |
</details>

<details>
<summary> Dye Item </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.10.0+` | data_api:command/dye_item | Calculates a dye value by averaging colors the same way vanilla dye crafting works <br></br><br>Both "base" and "inputs" can use the following parameters:</br> <br>`{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{score: {name: "...", objective: "..."}}`, `{nbt: "...", storage: "..."}`, `{slot: "...", target: "...", type: "..."}` | {`base: {...}`, `inputs: [...]`}</br> |
</details>

<details>
<summary> Give Item </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | global:`give` | Summons an item | {`item: "..."`} <br>{item: {`components: {...}`, `count: ...`, `id: "..."`}}</br> |
</details>

<details>
<summary> Modify Data </summary>

| MC Version | DP Update | Function | Description | Key | Macro Args |
| :-: | :-: | :- | :- | :- | :- |
| `1.21.4` | `v1.8.0 to v1.8.4` | data_api:command/`set_player_data` | Sets data similar to the [/data](https://minecraft.wiki/w/Commands/data) command but it works on players too <br></br><br>Can modify the following data:</br><br></br>`EnderItems`, `Dimension`, `Inventory`, `playerGameType`, `Pos`, `Rotation`, `SelectedItem`, `XpLevel`</br> | | {`nbt: "..."`, `value: ...`} |
| `1.21.5` | `v1.8.5` | data_api:command/`modify_player_data` | Sets data similar to the [/data](https://minecraft.wiki/w/Commands/data) command but it works on players too <br></br><br>Can modify the following data:</br><br></br>`EnderItems`, `Dimension`, `equipment`, `Inventory`, `playerGameType`, `Pos`, `Rotation`, `respawn`, `SelectedItem`, `XpLevel`</br> | | {`action: "</DATA_ACTIONS>"`, `nbt: "..."`, `value: ...`} |
| `1.21.5 to 1.21.8` | `v1.9.0 to v1.9.2` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`array/<#ARRAY_ACTIONS>`, `convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `player`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | #ARRAY_ACTIONS:<br>`reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br> <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#PLAYER_DATA:</br><br>`{...}`, `Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `Pos`, `respawn`, `Rotation`, `SelectedItem`, `XpLevel`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_lowercase`, `to_uppercase`</br>  | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>player -> {`action: "<#/DATA_ACTIONS>"`, `nbt: "<#PLAYER_DATA>"`, `value: ...`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |
| `1.21.5 to 1.21.11` | `v1.9.3 to v1.9.7` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`array/<#ARRAY_ACTIONS>`, `convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `player`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | #ARRAY_ACTIONS:<br>`replace`, `reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br> <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`absolute_value`, `add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#PLAYER_DATA:</br><br>`{...}`, `Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `Pos`, `respawn`, `Rotation`, `SelectedItem`, `XpLevel`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_lowercase`, `to_uppercase`</br>  | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>array/replace -> {`...`, `index: ...`, `value: ...`}</br> <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>player -> {`action: "<#/DATA_ACTIONS>"`, `nbt: "<#PLAYER_DATA>"`, `value: ...`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |
| `1.21.5+` | `v1.10.0+` | data_api:command/modify_data/`...` | Replaces data based on specifications <br></br><br>Uses the following parameters:</br><br></br>`array/<#ARRAY_ACTIONS>`, `color/<#COLOR_ACTIONS>`, `convert`, `export`, `import`, `integer/<#INTEGER_ACTIONS>`, `player`, `return`, `string/<#STRING_ACTIONS>`, `trim`</br> | #ARRAY_ACTIONS:<br>`merge`, `replace`, `reverse_order`, `shuffle_order`,`to_compound`, `to_string`</br> <br></br><br>#COLOR_ACTIONS:</br><br>`dec_to_<hex \| id \| rgb>`, `hex_to_<dec \| id \| rgb>`, `id_to_<dec \| hex \| rgb>`, `rgb_to_<dec \| hex \| id>`</br> <br></br><br>#DATA_TYPES:</br><br></br>`array`, `boolean`, `byte`, `compound`, `double`, `float`, `int`, `item`, `long`, `short`, `string`</br> <br></br><br>#EXPORT_SELECTORS:</br><br></br>`block`, `chiseled_bookshelf`, `container`, `ender_chest`, `entity`, `inventory`, `nbt`, `score`, `slot`, `storage`</br> <br></br><br>#IMPORT_SELECTORS:</br><br></br>`block`, `color`, `entity`, `entity_id`, `function`, `loot`, `loot_table`, `nbt`, `range`, `score`, `slot`, `storage`</br> <br></br><br>#INTEGER_ACTIONS:</br><br>`absolute_value`, `add`, `divide`, `modify`, `restrict`, `square`, `square_root`</br> <br></br><br>#PLAYER_DATA:</br><br>`{...}`, `active_effects`, `Dimension`, `EnderItems`, `equipment`, `Inventory`, `playerGameType`, `previousPlayerGameType`, `Pos`, `recipeBook`, `respawn`, `Rotation`, `SelectedItem`, `Tags`, `XpLevel`</br> <br></br><br>#RANGE_SELECTORS:</br><br>`{max: ..., min: ...}`, `[..., ...]`</br> <br></br><br>#STRING_ACTIONS:</br><br>`to_array`, `to_case`</br> | {`nbt: "..."`,  `target: "..."`, `type: "..."`} <br></br><br>array/merge -> {`...`,`action: "<append \| insert # \| prepend>"`, `value: [...]`}</br></br><br>array/replace -> {`...`, `index: ...`, `value: ...`}</br> <br></br><br>color/..._to_id -> {`...`, `pool: "<all \| dye \| effect \| text \| trim>"`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br> <br></br><br>convert -> {`...`, `return: "<#DATA_TYPES>"`}</br> <br></br><br>export -> {`from: <...\|{#/DATA_SELECTORS}>`, `to: {<#EXPORT_SELECTORS>}`}</br> <br></br><br>import -> {`from: {<#IMPORT_SELECTORS>}`, `to: {<#/DATA_SELECTORS>}`}</br> <br></br><br>integer/... -> {`...`, `value: ...`}</br><br>integer/restrict -> {`...`, `range: <#RANGE_SELECTORS>`}</br><br>integer/square & integer/square_root -> {`...`}</br> <br></br><br>player -> {`action: "<#/DATA_ACTIONS>"`, `nbt: "<#PLAYER_DATA>"`, `value: ...`}</br> <br></br><br>string/to_case -> {`...`, `case: "<lower \| upper>"`}</br><br>string/count & string/split -> {`...`, `chars: ["..."]`}</br> <br></br><br>trim -> {`nbt: ["..."]`, `target: "..."`, `type: "..."`}</br> |
</details>

<details>
<summary> Raycast </summary>

Runs a command either on the block or as the entity you're looking at. The following temporary tags are also applied to help targeting: `raycast.block`, `raycast.entity`, `raycast.user`

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.2 to 1.21.4` | `v1.7.0 to v1.8.2` | data_api:command/raycast/`...` | Runs a [command](https://minecraft.wiki/w/Commands) on the position you're looking at <br></br><br>Can use the following parameters:</br><br>`on_block(_with_cast)`, `on_block_and_entity(_with_cast)`, `on_entity(_with_cast)` | {`cast: "..." (with_cast only)`, `command: "..."`, `distance: ...`, `entity: "..."`} <br></br><br>on_block(with_cast) -> {`cast: "..." (with_cast only)`, `command: "..."`, `distance: ...`}</br> |
| `1.21.4+` | `v1.8.3+` | data_api:command/raycast/`...` | Runs a [command](https://minecraft.wiki/w/Commands) on the position you're looking at <br></br><br>Can use the following parameters:</br><br>`on_block(_with_context)`, `on_block_and_entity(_with_context)`, `on_entity(_with_context)` | {`command: "..."`, `context: "..." (with_context only)`, `distance: ...`, `entity: "..."`} <br></br><br>on_block(with_context) -> {`command: "..."`, `context: "..." (with_cast only)`, `distance: ...`}</br> |
</details>

<details> 
<summary> Remove Entity </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/remove/`...` | Removes 1 from an [item](https://minecraft.wiki/w/Item) entity's `count` or kills entity without [drops](https://minecraft.wiki/w/Loot_Table)/[particle effects](https://minecraft.wiki/w/Particles) <br></br><br>Can use the following parameters:</br><br>`entity`, `item` |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:run/commands/remove_`...` | Removes 1 from an [item](https://minecraft.wiki/w/Item) entity's `count` or kills entity without [drops](https://minecraft.wiki/w/Loot_Table)/[particle effects](https://minecraft.wiki/w/Particles) <br></br><br>Can use the following parameters:</br><br>`entity`, `item` |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | data_api:run/commands/`remove` | Kills an entity without [drops](https://minecraft.wiki/w/Loot_Table)/[particle effects](https://minecraft.wiki/w/Particles) |
| `1.21 to 1.21.3` | `v1.6.0 to v1.7.2` | data_api:command/`remove` | Kills an entity without [drops](https://minecraft.wiki/w/Loot_Table)/[particle effects](https://minecraft.wiki/w/Particles) |
| `1.21.4+` | `v1.8.0+` | data_api:entity/`remove` | Kills an entity without [drops](https://minecraft.wiki/w/Loot_Table)/[particle effects](https://minecraft.wiki/w/Particles) |
</details>


<details>
<summary> Set Count & Damage </summary>

Runs a command either on the block or as the entity you're looking at. The following temporary tags are also applied to help targeting: `raycast.block`, `raycast.entity`, `raycast.user`

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | data_api:command/`set_<count\|damage>` | Modifies the <count\|damage> of an [item](https://minecraft.wiki/w/Item) | {`add: <false\|true>`, `slot: "..."`, `target: "..."`, `type: "..."`, `value: ...`} |
</details>

<details>
<summary> Set Villager Trades </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | data_api:entity/villager/`append_trade` | Adds [items](https://minecraft.wiki/w/Item) to a villager's trade pool `(custom items too)` <br></br><br>`#TRADE_DATA` uses the following values:</br><br>`buy: <"..."\|{...}\|[...]>`, `buyB: <"..."\|{...}> (optional)`, `sell: <"..."\|{...}>`, `/ALL_OTHER_TRADE_DATA`</br> | {`trade: {<#TRADE_DATA>}`, `villager: "..."`} |
</details>

<details>
<summary> Summon Entity </summary>

| MC Version | DP Update | Function | Description | Macro Args |
| :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.10.0+` | global:`summon` | Summons an entity | {`entity: "..."`} <br>{entity: {`convert_user: true (optional)`, `count: <1-640> (optional)`, `id: "..."`, `position: <"..." \| [...]> (optional)`, `nbt: {...} (optional)`}}</br> |
</details>

<details>
<summary> † Tag Thrower </summary>

| MC Version | DP Update | Function | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:run/commands/`tag_thrower` | Tags an [item](https://minecraft.wiki/w/Item)'s thrower with `dev.TempThrower` to be targeted. Must be removed when finished (run as item entity)  |
| `1.20.2+` | `VANILLA` | REMOVED | Made obsolete by `macros` |
</details>

<br></br>
### Item Modifiers

<details>
<summary> Dye Randomly </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.6` | `v1.3.0 to v1.5.6` | data_api:function/dye_randomly | Sets a random [dye](https://minecraft.wiki/w/Dye) color |
| `1.21 to 1.21.5` | `v1.6.0 to v1.8.5` | data_api:function/dye_randomly | Sets a random [dye](https://minecraft.wiki/w/Dye)/[potion](https://minecraft.wiki/w/Effect_colors/Potions_table) color |
| `1.21.5 to 1.21.11` | `v1.9.0 to v1.9.7` | data_api:function/dye_randomly | Sets a random [dye](https://minecraft.wiki/w/Dye)/[potion](https://minecraft.wiki/w/Effect_colors/Potions_table)/[trim](https://minecraft.wiki/w/Smithing_Template) color |
| `1.21.5+` | `v1.10.0+` | data_api:function/dye_randomly | Sets a random [dye](https://minecraft.wiki/w/Dye)/[potion](https://minecraft.wiki/w/Effect_colors/Potions_table)/[text](https://minecraft.wiki/w/Formatting_codes)/[trim](https://minecraft.wiki/w/Smithing_Template) color |
</details>

<details>
<summary> † Food Presets </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.20.5 to 1.21.1` | `v1.5.0 v1.6.3` | minecraft:food_preset/`...` | Sets the `"minecraft:food"` data of an [item](https://minecraft.wiki/w/Food) from vanilla minecraft |
| `1.21.2+` | `REDUNDANT` | REMOVED | Not useful enough to keep |
</details>

<details>
<summary> Set Color </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | dev:set_nbt/display/color/`...` | Dye item based on [dye](https://minecraft.wiki/w/Dye) colors |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:function/set_color/`...` | Dye item based on [dye](https://minecraft.wiki/w/Dye) colors |
| `1.20.5 to 1.21.5` | `v1.5.0 to v1.8.5` | data_api:function/set_color/`...` | Dye item based on [dye](https://minecraft.wiki/w/Dye)/[potion](https://minecraft.wiki/w/Effect_colors/Potions_table) colors |
| `1.21.5 to 1.21.11` | `v1.9.0 to v1.9.7` | data_api:function/set_color/`...` | Dye item based on [dye](https://minecraft.wiki/w/Dye)/[potion](https://minecraft.wiki/w/Effect_colors/Potions_table)/[trim](https://minecraft.wiki/w/Smithing_Template) colors |
| `1.21.5+` | `v1.10.0+` | data_api:function/set_color/`...` | Dye item based on [dye](https://minecraft.wiki/w/Dye)/[potion](https://minecraft.wiki/w/Effect_colors/Potions_table)/[text](https://minecraft.wiki/w/Formatting_codes)/[trim](https://minecraft.wiki/w/Smithing_Template) colors |
</details>

<details>
<summary> † Set Count </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.2` | dev:set_count/`<add\|remove\|set>`_`...` | Adds, removes, or sets an [item](https://minecraft.wiki/w/Item)'s `count` nbt |
| `1.20.2 to 1.21.5` | `v1.3.0 to v1.8.5` | data_api:set_count/`<add\|remove\|set>`_`...` | Adds, removes, or sets an [item](https://minecraft.wiki/w/Item)'s `count` nbt |
| `1.21.5+` | `v1.9.0+` | REMOVED | Made redundant by function: `data_api:command/set_count` |
</details>

<details>
<summary> Set Potion Color </summary>

| MC Version | DP Update | Modifier | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:function/set_potion_color/`...` | Set an item's `CustomPotionColor` based on [effect](https://minecraft.wiki/w/Effect_colors/Potions_table) colors |
| `1.20.5+` | `v1.5.0+` | REMOVED | [item modifiers](https://minecraft.wiki/w/Item_modifier) now set data instead of merge(?) |
</details>


<br></br>
### NBT Tags

<details>
<summary> Allow in Bookshelf </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`book: true`}} | Allows item to be placed inside a [chiseled bookshelf](https://minecraft.wiki/w/Chiseled_Bookshelf) |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data": {`book: true`}} | Allows item to be placed inside a [chiseled bookshelf](https://minecraft.wiki/w/Chiseled_Bookshelf) |
</details>

<details>
<summary> Drop From Inventory </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.4` | `v0.2 to v1.4.1` | {data: {`inv_drop: true`}} | Sets an [item](https://minecraft.wiki/w/Item) to drop from a player's inventory |
| `1.20.5+` | `v0.5.0+` | {"minecraft:custom_data": {`drops_from_inventory: true`}} | Sets an [item](https://minecraft.wiki/w/Item) to drop from a player's inventory |
</details>

<details>
<summary> † Food </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | {data: {Effects: [{`id: "dev:preset"`, `item`: `"..."`}]}} | Copies the [effects](https://minecraft.wiki/w/Effect) of vanilla foods when consumed |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {Effects: [{`id: "data_api:preset"`, `item`: `"..."`}]}} | Copies the [effects](https://minecraft.wiki/w/Effect) of vanilla foods when consumed |
| `1.16 to 1.20.4` | `v0.0 to v1.4.1` | {data: {Effects: [{`id: "minecraft:saturation"`, `lvl`: `<1 to 255>`}]}} | Adds [saturation](https://minecraft.wiki/w/Saturation) when consumed |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:food": {...}` |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | {data: {`ReturnItem`: "`...`"}} | Returns a specified [item](https://minecraft.wiki/w/Item) when consumed <br></br><br>Can use the following values:</br><br>`minecraft:bowl`, `minecraft:bucket`, `minecraft:glass_bottle`, `minecraft:stick`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`return_item`: "`...`"}} | Returns a specified [item](https://minecraft.wiki/w/Item) when consumed <br></br><br>Can use the following values:</br><br>`minecraft:bowl`, `minecraft:bucket`, `minecraft:glass_bottle`, `minecraft:stick`</br>  |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`return_item`: {`...`}}} | Returns a specified [item](https://minecraft.wiki/w/Item) when consumed</br> <br></br><br>Can use the following parameters:</br><br>`components: {...}`, `count: ...`, `id: "..."`</br> |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:food": {using_converts_to: {...}}` |
</details>

<details>
<summary> † Fireproofing </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.1` | {data: {`FireCMD`: `...`}} <br>{data: {`Fireproof: true`}}</br> | Sets `custom_model_data` of the temporary [netherite_scrap](https://minecraft.wiki/w/Netherite_Scrap) <br>Turns into `netherite_scrap` when on fire; returns to normal in your inventory</br> |
| `1.17 to 1.20.2` | `v0.2` | {data: {`fire_cmd`: `...`}} <br>{data: {`fireproof: true`}}</br> | Sets `custom_model_data` of the temporary `netherite_scrap` <br>Turns into [netherite_scrap](https://minecraft.wiki/w/Netherite_Scrap) when on fire; returns to normal in your inventory</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`fireproof: true`}} | Makes [item](https://minecraft.wiki/w/Item) `invulnerable` when set on fire |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:fire_resistant": {}` |
</details>

<details>
<summary> Item Commands </summary>

Notes:
- *The hand of the last `attack|consume|use` [item](https://minecraft.wiki/w/Item) run will be stored on the [scoreboard](https://minecraft.wiki/w/Scoreboard) objective: `item.HandUsed (v1.8.3 and below)`, and `item.hand_used (v1.8.3+)`*
- *The slot of the last `tick` [item](https://minecraft.wiki/w/Item) run will be stored on the [scoreboard](https://minecraft.wiki/w/Scoreboard) objective: `item.SlotUsed (v1.8.2 and below)`, and `item.slot_used (v1.8.3+)`*

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.4` | `v0.2 to v1.4.1` | {data: {`delete: true`}} | Deletes [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`copy_data`: {`...`}}} | Copies from provided data to [item](https://minecraft.wiki/w/Item_(entity)) when dropped or spawned in  <br></br><br>Can use the following parameters:</br><br>`{block: "...", nbt: "..."}`, `{entity: "...", nbt: "..."}`, `{id: "..."}`, `{loot: "..."}`, `{storage: "..."}`, `{nbt: "..."}`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`run_command`: "`...`"}} | Runs a [command](https://minecraft.wiki/w/Commands) when the [item](https://minecraft.wiki/w/Item) is dropped or spawned in |
| `1.16 to 1.20.2` | `v0.2` | {`summon`: "`...`"} | Summons an [entity](https://minecraft.wiki/w/Entity) when the item is dropped or spawned in |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`summon`: {`...`}}} | Summons an [entity](https://minecraft.wiki/w/Entity) when the item is dropped or spawned in <br></br><br>Can use the following parameters:</br><br>`{type: "..."}`, `{nbt: "..."}`, `{position: "..."}`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`use`: {`...`}}} | Sets a use function to an [item](https://minecraft.wiki/w/Item) <br></br><br>Can use the following parameters:</br><br>`delete: true`, `disable_riding: true`, `hand: "<mainhand\|offhand>"`, `run_command: "..."` |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`<#TRIGGER_TYPE>`: {`...`}}} | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters:</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `convert_item: {...} (!consume)`, `delete: true (!consume)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `run_command: "..."`, `slot: ... (tick)`, `summon: "..."`</br> |
| `1.21 to 1.21.1` | `v1.6.0 to v1.6.3` | {"minecraft:custom_data": {`<#TRIGGER_TYPE>`: {`...`}}} | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `convert_item: {...} (!consume)`, `delete: true (!consume)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `run_command: "..."`, `slot: ... (tick)`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |
| `1.21.2` | `v1.7.0 to v1.7.1` | {"minecraft:custom_data": {`<#TRIGGER_TYPE>`: {`...`}}} | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `convert_item: {...} (!consume)`, `cooldown: ... (use)`, `delete: true (!consume)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `playsound: "..."`, `predicate: "..."`, `run_command: "..."`, `slot: ... (tick)`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |
| `1.21.3 to 1.21.4` | `v1.7.2 to v1.8.2` | {"minecraft:custom_data": {`<#TRIGGER_TYPE>`: {`...`}}} | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`attack`, `consume`, `drop`, `tick`, `use`</br> <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `convert_item: {...} (!consume)`, `cooldown: ... (use)`, `delete: true (!consume)`, `disable_riding: true (use)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `hand: "<mainhand\|offhand> (!drop, !tick)"`, `loot: "..."`, `max_uses: ...`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `predicate: "..."`, `run_command: "..."`, `slot: ... (tick)`, `sound: "..."`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`item_commands`: [{trigger: "`<#TRIGGER_TYPE>`", `...`}]}} | Runs commands when triggered <br></br><br>`#TRIGGER_TYPE` uses the following parameters::</br><br>`"data_api:dropped_item"`, `"data_api:equipped_item"`, `"minecraft:consume_item"`, `"minecraft:player_hurt_entity"`, `"minecraft:tick"`, `"minecraft:using_item"`</br> <br></br><br>Can use the following parameters:</br><br>`convert_item: {...} (!consume)`, `delete: true (!consume)`, `entity_data: {...} (!consume, !use)`, `function: "..."`, `loot: "..."`, `on_ground: true (drop)`, `on_target: true`, `particle: "..."`, `predicate: "..."`, `run_command: "..."`, `slot: ...`, `sound: "..."`, `summon: "..."`, `swap: [...] (!consume, !drop)`</br> |

| MC Version | DP Update | "minecraft:custom_data" | Description |
| :-: | :-: | :- | :- |
| `1.21.4+` | `v1.8.3+` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `checked: <true\|false>`, `cooldown: ... (use)`, `disable_riding: true`, `max_uses: ...`, `type: "..."`, `swap_id: ...`</br> |
| `1.21.5 to 1.21.10` | `v1.9.0 to v1.9.5` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `checked: <true\|false>`, `cooldown: ... (use)`, `dismount: true`, `max_uses: ...`, `type: "..."`, `swap_id: ...`</br> |
| `1.21.5+` | `v1.9.6+` | {`item_command_data`: {`...`}} | Data used for Item Commands <br></br><br>Can use the following parameters:</br><br>`apply_damage: true`, `checked: <true\|false>`, `cooldown: ... (use)`, `max_uses: ...`, `swap_id: ...`</br> |

</details>

<details>
<summary> Make Compostable </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`compost`: `...`}} | Allows item to interact with the [composter](https://minecraft.wiki/w/Composter) <br></br><br>Can use the following parameters:</br><br>`<1-100>`, `false`, `true` |
| `1.20.5 to 1.21.4` | `v1.5.0 to v1.8.4` | {"minecraft:custom_data": {`compost`: `...`}} | Allows item to interact with the [composter](https://minecraft.wiki/w/Composter) <br></br><br>Can use the following parameters:</br><br>`<1-100>`, `false`, `true` |
| `1.21.5+` | `v1.8.5+` | {"minecraft:custom_data": {`compostable`: {`...`}}} | Allows item to interact with the [composter](https://minecraft.wiki/w/Composter) <br></br><br>Can use the following parameters:</br><br>`chance: <1-100>` |
</details>

<details>
<summary> † Original Name </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.4` | `v0.0 to v1.4.1` | {display: {`OriginalName`: `'{...}'`}} | If item's `display` name matches this value it will not show up when placed in an [item frame](https://minecraft.wiki/w/Item_Frame) |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:item_name": "..."` |
</details>

<details>
<summary> Place on Crafting Station </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`craftable_on`: ["`...`"]}} | Used with [block entities](https://github.com/GenMode/Minecraft/wiki/Data-API#blocks) as an option for custom recipes. <br></br><br>Can use the following parameters:</br><br>`"minecraft:anvil"`, `"minecraft:enchanting_table"`, `"minecraft:fletching_table"`, `"minecraft:smithing_table"` |
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | {"minecraft:custom_data": {`craftable_on`: ["`...`"]}} | Used with [block entities](https://github.com/GenMode/Minecraft/wiki/Data-API#blocks) as an option for custom recipes. <br></br><br>Can use the following parameters:</br><br>`"minecraft:anvil"`, `"minecraft:enchanting_table"`, `"minecraft:fletching_table"`, `"minecraft:smithing_table"` |
| `1.21 to 1.21.4` | `v1.6.0 to v1.8.2` | {"minecraft:custom_data": {`craftable_on`: ["`...`"]}} | Used with [block entities](https://github.com/GenMode/Minecraft/wiki/Data-API#blocks) as an option for custom recipes. <br></br><br>Can use the following parameters:</br><br>`"minecraft:anvil"`, `"minecraft:enchanting_table"`, `"minecraft:fletching_table"`, `"minecraft:loom"`, `"minecraft:smithing_table"` |
| `1.21.4+` | `v1.8.3+` | {"minecraft:custom_data": {`craftable_on`: {blocks: ["`...`"]}}} | Used with [block entities](https://github.com/GenMode/Minecraft/wiki/Data-API#blocks) as an option for custom recipes. <br></br><br>Can use the following parameters:</br><br>`"minecraft:anvil"`, `"minecraft:enchanting_table"`, `"minecraft:fletching_table"`, `"minecraft:loom"`, `"minecraft:smithing_table"` |
</details>

<details>
<summary> † Prevent Equipping </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {`no_equip: true`}} | Prevents [entities](https://minecraft.wiki/w/Entity) from wearing item  |
| `1.20.2+` | `v1.3.0+` | {data: {`prevent_equip: true`}} | Prevents [entities](https://minecraft.wiki/w/Entity) from wearing item |
| `1.20.5 to 1.21.1` | `v1.5.0 to v1.6.3` | {"minecraft:custom_data": {`prevent_equip: true`}} | Prevents [entities](https://minecraft.wiki/w/Entity) from wearing item |
| `1.21.2+` | `VANILLA` | REMOVED | Made obsolete by `"!minecraft:equippable"` |
</details>

<details>
<summary> Prevent Fuel Use </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.2` | {data: {`no_burn: true`}} | Prevents item from being used as [fuel](https://minecraft.wiki/w/Smelting#Fuel) |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`prevent_fuel: true`}} | Prevents item from being used as [fuel](https://minecraft.wiki/w/Smelting#Fuel) |
| `1.20.5+` | `v1.5.0+` | {"minecraft:custom_data": {`prevent_fuel: true`}} | Prevents item from being used as [fuel](https://minecraft.wiki/w/Smelting#Fuel) |
</details>

<details>
<summary> † Prevent Stacking </summary>

| MC Version | DP Update | NBT Tag | Description |
| :-: | :-: | :- | :- |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | {data: {`no_stack: true`}} | Prevents an [item](https://minecraft.wiki/w/Item) from stacking with other items |
| `1.20.5+` | `VANILLA` | REMOVED | Made obsolete by `"minecraft:max_stack_size": ...` |
</details>


<br></br>
### Objectives

<details>
<summary> † Match Brightness </summary>

| MC Version | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.20 to 1.20.2` | `v0.2` | dev.DsplLight | Set [display entity](https://minecraft.wiki/w/Display)'s brightness level based on surroundings instead of location. <br>Set to `-1` to initialize</br> |
| `1.20.2 to 1.21.4` | `v1.3.0 to v1.8.4` | match.Brightness | Set [display entity](https://minecraft.wiki/w/Display)'s brightness level based on surroundings instead of location. <br>Set to `-1` to initialize</br> |
| `1.21.5+` | `REDUNDANT` | REMOVED | Not useful enough to keep |
</details>

<details>
<summary> Set Light </summary>

| MC Versions | DP Update | Objective | Description |
| :-: | :-: | :- | :- |
| `1.17 to 1.20.2` | `v0.0 to v0.2` | dev.SetLight | Set a [light block](https://minecraft.wiki/w/Light_Block) where the entity is standing <br>Light level depends on the score</br> |
| `1.20.2 to 1.21.10` | `v1.3.0 to v1.9.5` | set.Light | Set a [light block](https://minecraft.wiki/w/Light_Block) where the entity is standing <br>Light level depends on the score</br> |
| `1.21.9+` | `v1.9.6+` | set.light | Set a [light block](https://minecraft.wiki/w/Light_Block) where the entity is standing <br>Light level depends on the score</br> |
</details>


<br></br>
### Predicates

<details>
<summary> † Attributes </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:entity_properties/attributes/`...` | Checks if entity has a specified [attribute](https://minecraft.wiki/w/Attribute) |
| `1.20.2 to 1.21.4` | `v1.3.0 to v1.8.4` | data_api:attributes/`...` | Checks if entity has a specified [attribute](https://minecraft.wiki/w/Attribute) |
| `1.21.5+` | `REDUNDANT` | REMOVED | Not useful enough to keep |
</details>

<details>
<summary> Effects </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:entity_properties/effects/`...` | Checks if entity has a specified potion [effect](https://minecraft.wiki/w/Effect) |
| `1.20.2 to 1.21.10` | `v1.3.0 to v1.9.6` | data_api:effects/`...` | Checks if entity has a specified potion [effect](https://minecraft.wiki/w/Effect) |
| `1.21.5+` | `v1.9.7+` | minecraft:effects/`...` | Checks if entity has a specified potion [effect](https://minecraft.wiki/w/Effect) |
</details>

<details>
<summary> Flags </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.1` | dev:entity_properties/flags/`...` | Checks the state of an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`is_baby`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_sitting`, `is_sneaking`</br> |
| `1.16 to 1.20.2` | `v0.2` | dev:entity_properties/flags/`...` | Checks the state of an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`has_been_bred`,`is_baby`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_sitting`, `is_sneaking`</br> |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:flags/`...` | Checks the state of an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`has_been_bred`, `is_baby`, `is_crouching`, `is_dead`, `is_hurt`, `is_moving`, `is_on_fire`, `is_riding`, `is_sitting`, `is_sleeping`, `is_sneaking`, `is_sprinting`, `is_swimming`</br> |,
| `1.20.5 to 1.20.6` | `v1.5.0 to v1.5.6` | data_api:flags/`...` | Checks the state of an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`has_bred`, `is_baby`, `is_crouching`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_scared`, `is_sitting`, `is_sleeping`, `is_sneaking`, `is_sprinting`, `is_swimming`, `on_fire`</br> |
| `1.21 to 1.21.10` | `v1.6.0 to v1.9.7` | data_api:flags/`...` | Checks the state of an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`has_bred`, `is_baby`, `is_crouching`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_scared`, `is_sitting`, `is_sleeping`, `is_sneaking`, `is_sprinting`, `is_swimming`, `on_fire`</br> |
| `1.21.3 to 1.21.10` | `v1.7.2 to v1.9.7` | data_api:flags/`...` | Checks the state of an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`has_bred`, `is_baby`, `is_crouching`, `is_dead`, `is_flying`, `is_hurt`, `is_moving`, `is_riding`, `is_scared`, `is_sitting`, `is_sleeping`, `is_sneaking`, `is_sprinting`, `is_swimming`, `looking_at_entity`, `on_fire`, `on_ground`</br> |
| `1.21.5+` | `v1.9.7+` | `*`:flags/`...` | Checks the state of an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters from the `data_api` namespace:</br><br>`has_bred`, `is_crouching`, `is_dead`, `is_hurt`, `is_moving`, `is_riding`, `is_scared`, `is_sitting`, `is_sleeping`, `looking_at_entity`</br> <br></br><br>Can use the following parameters from the `minecraft` namespace:</br><br>`is_baby`, `is_fall_flying`, `is_flying`, `is_in_water`, `is_sneaking`, `is_sprinting`, `is_swimming`, `on_fire`, `on_ground`</br> |
</details>

<details>
<summary> Input </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.21.2+` | `v1.7.0+` | data_api:input/`...` | Checks if [player](https://minecraft.wiki/w/Player) pressed a specific input <br></br><br>Can use the following parameters:</br> <br>`backward`, `forward`, `jump`, `left`, `right`, `sneak`, `sprint` |
</details>

<details>
<summary> Light Level </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:location_check/light/`<is\|max\|min>`_`...` | Checks if location's [light level](https://minecraft.wiki/w/Light) is above, below, or matches a specific value |
| `1.20.2+` | `v1.3.0+` | data_api:location_check/light/`<is\|max\|min>`_`...` | Checks if location's [light level](https://minecraft.wiki/w/Light) is above, below, or matches a specific value  |
</details>

<details>
<summary> Random Chance </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.16 to 1.20.2` | `v0.0 to v0.2` | dev:random_chance/`...`\_of\_20 | Is true between two values at [random](https://minecraft.wiki/w/Predicate) |
| `1.20.2 to 1.20.4` | `v1.3.0 to v1.4.1` | data_api:random_chance/`...`\_of\_20 | Is true between two values at [random](https://minecraft.wiki/w/Predicate)  |
| `1.20.5+` | `v1.5.0+` | data_api:random_chance/`...`\_of\_100 | Is true between two values at [random](https://minecraft.wiki/w/Predicate)  |
</details>

<details>
<summary> Trigger </summary>

| MC Version | DP Update | Predicate | Description |
| :-: | :-: | :- | :- |
| `1.21.5 to 1.21.10` | `v1.9.0 to v1.9.5` | data_api:trigger/`...` | Meant to be referenced in ["minecraft:tick"](https://minecraft.wiki/w/Advancement_definition) advancements <br></br><br>Can use the following parameters:</br><br>`dead`, `player_slept`, `revived`</br> |
| `1.21.9+` | `v1.9.6+` | data_api:trigger/`...` | Meant to be referenced in ["minecraft:tick"](https://minecraft.wiki/w/Advancement_definition) advancements <br></br><br>Can use the following parameters:</br><br>`N/A`</br> |
</details>



<br></br>
### Storages
<details>
<summary> Color </summary>

| MC Version | DP Update | Name | Path | Description | Macro Args |
| :-: | :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.10.0+` | data_api:store | `color_values`[{`...`}] | Defines color values that are accessed by `data_api:command/modify_data/color/...` functions | {`dec: ...`, `hex: "..."`, `id: "..." (required)`, `rbg: <{...} \| [...]>`} |
</details>

<details>
<summary> Components </summary>

| MC Version | DP Update | Name | Path | Description | Macro Args |
| :-: | :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.9.0+` | global:store | `components`[{`...`}] | Sets components that can now be used in multiple commands such as `/function global:give` | {`id: "..." (required)`, `mode: "<dynamic \| function \| modifier>"`, `range: {max: ..., min: ...} (int only)`, `type: "<#/DATA_TYPES>"`, `<value: "..."\|values: [{key: "...", value: "..."}]>`} |
</details>

<details>
<summary> Data Types </summary>

| MC Version | DP Update | Name | Path | Description | Macro Args |
| :-: | :-: | :-: | :- | :- | :- |
| `1.21.5+` | `v1.10.0+` | data_api:store | `data_types`[{`...`}] | Sets `data` types and defines how they're handled when using the `data_api:command/modify_data/return` function | {`id: "..." (required)`, `type: "<command \| data \| function>"`, `value: <"..." \| ["..."]>`} |
</details>

<details>
<summary> Entities </summary>

| MC Version | DP Update | Name | Path | Description | Key |
| :-: | :-: | :-: | :- | :- | :- |
| `1.20.3 to 1.20.6` | `v1.4.0 to v1.5.6` | data:store | ENTITY.`<#ENTITY_TYPES>`[...].`function` | Sets an array of functions for an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`dead ("minecraft:player" only)`, `level_up ("#minecraft:villagers" only)`, `loadup`, `glow_item_frame ("#minecraft:item_frames" only)`, `item_frame ("#minecraft:item_frames" only)`, `revived ("minecraft:player" only)`, `villager ("#minecraft:villagers" only)`, `wandering_trader ("#minecraft:villagers" only)` | #ENTITY_TYPES:</br><br>`"minecraft:item"`, `"#minecraft:item_frames"`, `"minecraft:player"`, `"#minecraft:villagers"`</br> |
| `1.21` | `v1.6.0` | data_api:store | ENTITY.`<#ENTITY_TYPES>`[...].`function` | Sets an array of functions for an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`dead ("minecraft:player" only)`, `level_up ("#minecraft:villagers" only)`, `loadup`, `glow_item_frame ("#minecraft:item_frames" only)`, `item_frame ("#minecraft:item_frames" only)`, `revived ("minecraft:player" only)`, `villager ("#minecraft:villagers" only)`, `wandering_trader ("#minecraft:villagers" only)` | #ENTITY_TYPES:</br><br>`"minecraft:item"`, `"#minecraft:item_frames"`, `"minecraft:player"`, `"#minecraft:villagers"`</br> |
| `1.21 to 1.21.4` | `v1.6.1 to v1.8.4` | data_api:store | ENTITY.`<#ENTITY_TYPES>`[...].`function` | Sets an array of functions for an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`dead (player only)`, `level_up (villager only)`, `loadup`, `revived (player only)`</br> | #ENTITY_TYPES:</br><br>`"minecraft:item"`, `"minecraft:item_frame"`, `"minecraft:glow_item_frame"`, `"minecraft:player"`, `"minecraft:villager"`, `"minecraft:wandering_trader"`</br> |
| `1.21.5` | `v1.8.5` | data_api:store | entities.`<#ENTITY_TYPES>`[...].`function` | Sets an array of functions for an [entity](https://minecraft.wiki/w/Entity) <br></br><br>Can use the following parameters:</br><br>`dead (player only)`, `level_up (villager only)`, `revived (player only)`</br> | #ENTITY_TYPES:</br><br>`"minecraft:player"`, `"minecraft:villager"`</br> |
| `1.21.5+` | `v1.9.0+` | data_api:store | `villager_level_up`[...].`function` | Sets an array of functions to be run by a [villager](https://minecraft.wiki/Villager) when it levels up |
</details>



<br></br>
<br></br>
# Settings & Commands

<details>
<summary> Options </summary>

| Pack Version | Command | Description | Macro Args |
| :-: | :- | :- | :- | 
| `v0.0 to v0.1` | /function dev:settings | Summons a `settings book` | |
| `v0.2` | /function settings:data_api | Summons a `settings book` | |
| `v1.3.0 to v1.5.6` | /function gamerule:data_api/developer_mode | Toggles `"developer mode"` | {`set: "<true\|false>"`} |
| `v1.6.0 to v1.6.2` | /function gamerule:data_api/`...` | Toggles setting <br></br><br>Can use the following parameters:</br><br>`block_entities`, `developer_mode`</br> | {`set: "<true\|false>"`} |
| `v1.6.3 to v1.9.2` | /function gamerule:data_api/`...` | Toggles setting <br></br><br>Can use the following parameters:</br><br>`block_entities`, `developer_mode`, `load_text`</br> | {`set: "<true\|false>"`} |
| `v1.9.3+` | /function gamerule:data_api/`...` | Toggles setting <br></br><br>Can use the following parameters:</br><br>`block_entities`, `debug_mode`, `load_text`</br> | {`set: "<true\|false>"`} |
</details>

<details open>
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
| `1.19_v0.0` | `Jun-6th-2023` | **MISC:**<br>Launched "Developer Resources" • added `settings book`</br> <br></br><br>**FUNCTIONS:**</br><br>Added `disable_connected_hoppers` • added `feedback_null` • added `item_stop` • added `remove/...` • added `tag_thrower` • added `tellraw/clear`</br> <br></br><br>**ITEM MODIFIERS:**</br><br>Added `set_count/...` • added `set_damage/...`</br> <br></br><br>**ITEM NBT TAGS:**</br><br>Added `Duarbility` • added `Effects` • added `Enchantments` • added `Fireproof` • added `OriginalName` • added `ReturnItem`</br> <br></br><br>**OBJECTIVES:**</br><br>Added `dev.SetLight`</br> <br></br><br>**PREDICATES:**</br><br>Added `effects/...` • added `has_inventory_space` • added `is_riding` • added `is_sneaking` • added `in_void` • added `light/...` • added `random_chance/...`</br> |
| `1.20_v0.1` | `Jun-12th-2023` | **MISC:**<br>Added `Custom Mob Support`</br> <br></br><br>**OBJECTIVES:**</br><br>Added `dev.MaxHealth`</br> <br></br><br>**PREDICATES:**</br><br>Added `is_baby` • added `is_dead` • added `is_hurt` • added `is_moving` • added `is_sitting`</br> |
| `1.20_v0.2` | `Nov-8th-2023` | **MISC:**<br>Renamed to "Data API" • moved settings command</br> <br></br><br>**BLOCKS:**</br><br>Added customizable GUIs • converted [`#campfires`, `#cauldrons`, `crafting_table`, `composter`, `fletching_table`, `#furnaces`, `smithing_table`] into targetable entities</br> <br></br><br>**FUNCTIONS:**</br><br>Added `copy/name_to_customname` • added `copy/entity_data` • added `copy/entity_data_from_tag` • added `drop_item/...`</br> <br></br><br>**ITEMS & MODIFIERS:**</br><br>Added nbt tag `CustomHatData` • added nbt tag `delete: true` • added nbt tag `inv_drop: true` • added nbt tag `no_equip: true` • added nbt tag `summon` • added modifier `dev:set_nbt/display/color/...`</br><br>Renamed nbt tag `NoBurn: true` to `no_burn: true`</br> <br></br><br>**OBJECTIVES:**</br><br>Added `dev.DsplLight`<br></br>Removed `dev.Effect`</br> <br></br><br>**PREDICATES:**</br><br>Added `dev:location_check/is_lit` • added `dev:entity_properties/attributes/...` • added `dev:entity_properties/flags/has_been_bred`</br> |
| `1.20_v1.3.0` | `May-4th-2024` | **MISC:**<br>Changed namespace from `"dev"` to `"data_api"`</br> <br></br><br>**BLOCKS:**</br><br>Updated `"Block Entities"` [added: Anvil, Enchanting Table, Chiseled Bookshelf, Composter, & Jukebox] • updated `Custom GUIs` (added more `command` options & removed `page` limit)</br> <br></br><br>**ENTITIES:**</br><br>Updated `Custom Mobs` (added more `modelstates`, added `custom bucket data`, removed `death` framelimit)</br> <br></br><br>**FUNCTIONS:**</br><br>Added `run/commands/attribute` • added `run/commands/calculate`</br><br>Removed `dev:run/commands/array/...` • removed `dev:run/commands/copy/...` • removed `dev:run/commands/disable_connected_hoppers` • removed `dev:run/commands/item_stop` • removed `dev:run/commands/locate_floor` • removed `dev:run/commands/tag_thrower` • removed `dev:run/commands/tellraw/clear`</br><br>Renamed `dev:run/commands/remove/entity` to `"data_api:run/commands/remove_entity"` • renamed `dev:run/commands/remove/item` to `"data_api:run/commands/remove_item"`</br><br>Updated `run/commands/drop_item`</br> <br></br><br>**ITEM MODIFIERS:**</br><br>Added `function/dye_randomly` • added `function/set_potion_color`</br><br>Renamed `set_nbt/color/...` to `"function/set_color/..."`</br><br>Updated `set_count/...` • updated `set_damage/...`</br> <br></br><br>**NBT TAGS:**</br><br>Added `book` • added `compost` • added `copy_data` • added `craftable_on` • added `CustomArmorColor` • added `CustomRecordData` • added `CustomSmeltData` • added `no_stack` • added `use` • added `run_command`</br><br>Removed `FireCMD`</br><br>Renamed `dev:preset` to `"data_api:preset"` • renamed `Durability` to `CustomDurabilityData` • renamed `no_burn` to `"prevent_fuel"` • renamed `no_equip` to `"prevent_equip"`</br><br>Updated `preset` added `"chorus_fruit"` • updated `CustomDurabilityData` • updated `{data: {Enchantments: [...]}` (`name` now modifies based on `level`) • updated `summon` • updated `return_item` • updated `fireproof`</br> <br></br><br>**OBJECTIVES:**</br><br>Renamed `dev.AdvTrigger` to `"adv.Trigger"` • renamed `dev.DsplLight` to `"match.Brightness"` • renamed `dev.GUI` to `"gui.Page"` • renamed `dev.GUIbutton` to `"gui.Button"` • renamed `dev.SetLight` to `"set.Light"`</br> <br></br><br>**PREDICATES:**</br><br>Added `flags/is_crouching` • added `flags/is_on_fire` • added `flags/is_sleeping` • added `flags/is_sprinting` • added `flags/is_swimming`</br><br>Removed `location_check/block_is_lit` • removed `location_check/in_void`</br><br>Renamed `entity_settings/attributes/...` to `"attributes/..."` • renamed `entity_settings/effects/...` to `"effects/..."` • renamed `entity_settings/flags/...` to `"flags/..."`</br> <br></br><br>**SETTINGS:**</br><br>Added `gamerule:data_api/developer_mode`</br><br>Removed `settings:data_api`</br> |
| `1.20_v1.3.1` | `May-8th-2024` | **MISC:**<br>Misc `bug` fixes • misc `feedback text` changes • transfered `assets`</br> <br></br><br>**ENTITIES:**</br><br>Added nbt tag `track_color: true` to custom entities</br><br>Removed model tag `dead_suffocating` • removed model tag `hurt_suffocating` • removed model tag `suffocating`</br> |
| `1.20_v1.4.0` | `May-25th-2024` | **MISC:**<br>Updated to Minecraft `1.20.3`</br> <br></br><br>**BLOCKS:**</br><br>Updated `Block Entities`: taking items now uses `left-click` instead of `right-click` • updated `Block Entities`: taking items now uses `entity.item.pickup` sound effect instead of `block.wood.break`</br> <br></br><br>**FUNCTIONS:**</br><br>Removed `feedback_null`</br> <br></br><br>**NBT TAGS:**</br><br>Fixed bug with `CustomSmeltData` having failed `hopper outputs`</br> <br></br><br>**STORAGES:**</br><br>Added `ENTITY."minecraft:item"` • added `ENTITY."#minecraft:item_frames"` • added `ENTITY."minecraft:player"` • added `ENTITY."#minecraft:villagers"`</br> |
| `1.20_v1.4.1` | `May-28th-2024` | Updated to Minecraft `1.20.4`|
| `1.20_v1.5.0` | `Jun-12-2024` | **MISC:**<br>Fixed `Block Entities` bug with `#minecraft:pistons` • updated to Minecraft `1.20.5`</br> <br></br><br>**BLOCKS:**</br><br>Updated `Custom GUIs`</br> <br></br><br>**ENTITIES:**</br><br>Updated `Custom Mobs`</br> <br></br><br>**FUNCTIONS:**</br><br>Removed `run/commands/remove_item`</br><br>Updated `run/commands/remove_entity`</br> <br></br><br>**ITEM MODIFIERS:**</br><br>Added `minecraft:food_preset/...`</br><br>Removed `data_api:function/set_potion_color/...` • removed `data_api:set_damage/...`</br><br>Updated `data_api:function/set_color/...` • updated `data_api:set_count/...`</br> <br></br><br>**NBT TAGS:**</br><br>Added `attack` • added `consume` • added `tick`</br><br>Updated `book` • updated `compost` • updated `craftable_on` • updated `CustomArmorColor` • updated `CustomHatData` • updated `CustomRecordData` • updated `CustomSmeltData` • updated `inv_drop` • updated `prevent_fuel` • updated `use` • updated `return_item`</br> <br></br><br>**OBJECTIVES:**</br><br>Updated `set.Light`</br> <br></br><br></br><br>**PREDICATES:**</br><br>Added `flags/is_scared`</br><br>Updated `flags/has_been_bred` • updated `flags/is_on_fire` • updated `random_chance/...`</br> |
| `1.20_v1.5.1` | `Jun-16th-2024` | Misc changes |
| `1.20_v1.5.2` | `Jun-25th-2024` | **MISC:**<br>Updated `Custom GUIs` (added player & minecart guis)</br> <br></br><br>**NBT TAGS:**</br><br>Updated `custom_hat_data` • updated `tick`</br> |
| `1.20_v1.5.3` | `Jun-28th-2024` | **BUGS:**<br>Fixed bug where `convert_item` continuously drops item • fixed bug where `composters` couldn't use custom outputs • fixed bug where the `item_tags`/`tags` custom_data tag wouldn't clear • fixed bug where the `pack`/`pack_id` custom_data tag wouldn't clear</br> |
| `1.20_v1.5.4` | `Jul-1st-2024` | Fixed bug where `Campfires` disable `Hoppers` when not smelting |
| `1.20_v1.5.5` | `Jul-4th-2024` | Updated to Minecraft `1.20.6`|
| `1.20_v1.5.6` | `Jul-8th-2024` | Miscellaneous `bug` fixes |
| `1.21_v1.6.0` | `Jul-22th-2024` | **MISC:**<br>Renamed path `data_api:run/...` to `data_api: ...` • optimized code</br> <br></br><br>**BLOCKS:**</br><br>Fixed bug: `composter` custom output breaks with `hoppers`</br><br>Added `minecraft:loom` to `block_entities` list</br> <br></br><br>**CONTAINERS:**</br><br>Updated `gui` nbt tag • updated `data.GUI` to `data.gui` • updated `PlayerGUI` to `player_gui`</br> <br></br><br>**ENTITIES:**</br><br>Fixed bug: `custom_bucket_data` breaks in `creative mode`</br><br>Updated `custom_mob` (added `"flying"` model type)</br> <br></br><br>**FUNCTIONS:**</br><br>Removed `attribute`</br><br>Updated `calculate`</br> <br></br><br>**ITEM MODIFIERS:**</br><br>Updated `data_api:functions/dye_randomly` • updated `data_api:functions/set_color/...`</br> <br></br><br>**NBT TAGS:**</br><br>Removed `custom_record_data` • removed `return_item`</br><br>Renamed custom_armor_color to custom_armor_data</br> <br></br><br>**PREDICATES:**</br><br>Added `data_api:flags/can_see_sky` • added `data_api:flags/is_flying` • added `data_api:flags/on_ground`</br><br>Updated `data_api:attributes/...` • updated `data_api:effects/...`</br> <br></br><br>**STORAGES:**</br><br>Updated `data:store` to `data_api:store`</br> |
| `1.21_v1.6.1` | `Jul-31st-2024` | **CONTAINERS:**<br>Fixed `custom_gui` remove_page command • fixed bug with `custom_gui` buttons running when pages were swapped to</br> <br></br><br>**NBT TAGS:**</br><br>Fixed bug with `custom_armor_data` (no longer overides tooltip display)</br> <br></br><br>**STORAGES:**</br><br>Updated `ENTITY`</br> |
| `1.21_v1.6.2` | `Aug-6th-2024` | Fixed bug with detecting if this `datapack` is loaded |
| `1.21_v1.6.3` | `Aug-16th-2024` | **MISC:**<br>Updated to Minecraft `1.21.1`</br> <br></br><br>**COMMANDS:**</br><br>Fixed bug where `calculate` would return a number other than `0` for a false nbt check</br><br>Updated `calculate` (added parameter "restricted_output") • updated calculate ("mode" operation can now output multiple values)</br> <br></br><br>**CONTAINERS:**</br><br>Updated `minecart_gui` to also work on `minecraft:chest_boat`</br> <br></br><br>**SETTINGS:**</br><br>Added `load_text` toggle option</br> |
| `1.21_v1.7.0` | `Nov-8th-2024` | **MISC:**<br>Updated to Minecraft `1.21.2`</br> <br></br><br>**ENTITIES:**</br><br>Updated `custom_entity_data`</br> <br></br><br>**FUNCTIONS:**</br><br>Added `raycast/...`</br> <br></br><br>**ITEM MODIFIERS:**</br><br>Removed `food_preset/...`</br> <br></br><br>**NBT TAGS:**</br><br>Removed `custom_armor_data` • removed `custom_hat_data` • removed `prevent_equip`</br><br>Updated `use`</br> <br></br><br>**PREDICATES:**</br><br>Added `input/...`</br> <br></br><br>**SETTINGS:**</br><br>`blockEntities` is now set to `false` by default</br> |
| `1.21_v1.7.1` | `Nov-13th-2024` | Fixed `log-spam` bug |
| `1.21_v1.7.2` | `Dec-11th-2024` | **MISC:**<br>Updated to Minecraft `1.21.3`</br> <br></br><br>**NBT TAGS:**</br><br>Renamed `playsound` sub-data to match the vanilla `consumable` format</br> <br></br><br>**PREDICATES:**</br><br>Added `looking_at_entity` predicate</br> <br></br><br>**TAGS:**</br><br>Removed from `data_api:block_entities` [crafting_table, jukebox]</br> |
| `1.21_v1.8.0` | `Feb-21st-2025` | **MISC:**<br>Updated to Minecraft `1.21.4`</br> <br></br><br>**BUGS:**</br><br>Fixed `custom_mob` teleport incompatability • fixed `furnace` output inconsistency</br> <br></br><br>**CONTAINERS:**</br><br>Removed `custon_gui` support</br> <br></br><br>**FUNCTIONS:**</br><br>Added `drop_items` • added `run_command/...` • added `set_player_data`</br><br>Removed `reset_base_attributes`</br><br>Updated `command/remove` (now `entity/remove`)</br> <br></br><br>**NBT TAGS:**</br><br>Updated `apply_damage` sub-tag • updated `custom_entity_data` • updated `custom_smelt_data` (now `smelting_output`)</br> <br></br><br>**TAGS:**</br><br>Updated `data_api:compost/...`</br> |
| `1.21_v1.8.1` | `Feb-26th-2025` | Fixed `bugs` relating to `NBT tags` |
| `1.21_v1.8.2` | `Mar-19th-2025` | Fixed bug where `loot` won't summon through `command_from_data` |
| `1.21_v1.8.3` | `Apr-13th-2025` | **BUGS:**<br>Fixed `book` tag not playing sound when added to `chiseled_bookshelf` • fixed `crafting_station` `displays` disappearing • fixed `crafting_station` `interactions` disappearing when next to eachother • fixed `crafting_station` being unable to be `interacted` with</br> <br></br><br>**ENTITIES:**</br><br>Updated `block_entities`</br> <br></br><br>**FUNCTIONS:**</br><br>Updated `raycast`</br> <br></br><br>**NBT TAGS:**</br><br>Updated `craftable_on` • updated `item_commands`: added `[equip, player_hurt]`, merged `[attack, consume, drop, tick, use]`</br> <br></br><br>**OBJECTIVES:**</br><br>Updated `item.hand_used` • updated `item.slot_used`</br> |
| `1.21_v1.8.4` | `May-7th-2025` | Fixed `item_command` triggers: [`"data_api:dropped_item"`, `"minecraft:tick"`] • fixed function `command/apply_damage` ignoring `"minecraft:max_damage"` component • fixed function `command/calculate` mode operation |
| `1.21_v1.8.5` | `May-12th-2025` | **MISC:**<br>Updated to Minecraft `1.21.5`</br> <br></br><br>**BUGS:**</br><br>Fixed `composter` not being able to be interacted with</br> <br></br><br>**FUNCTIONS:**</br><br>Updated `modify_player_data` • updated `run_command/...`</br> <br></br><br>**ENTITIES:**</br><br>Updated `custom_mobs`</br> <br></br><br>**NBT TAGS:**</br><br>Updated `compostable`</br> <br></br><br>**OBJECTIVES:**</br><br>Removed `match.Brightness`</br> <br></br><br>**PREDICATES:**</br><br>Removed `attributes/...`</br> <br></br><br>**STORAGES:**</br><br>Updated `data_api:store` entities</br> |
| `1.21_v1.9.0` | `Jul-16th-2025` | **MISC:**<br>Updated to Minecraft `1.21.6`</br> <br></br><br>**ENTITIES:**</br><br>Updated `custom_mobs`</br> <br></br><br>**FUNCTIONS:**</br><br>Added </br><br></br>Added `data_api:command/modify_data/...`, `data_api:command/set_count`, `data_api:command/set_damage`, `data_api:entity/villager/append_trade`, add `global:give`</br><br>Updated `data_api:command/calculate` and `data_api:command/run_command/...`</br> <br></br><br>**ITEM MODIFIERS:**</br><br>Rmoved `set_count/...`</br><br>Updated `function/dye_randomly` and `function/set_color/...`</br> <br></br><br>**NBT TAGS:**</br><br>Updated `item_command_data`</br> <br></br><br>**PREDICATES:**</br><br>Added `data_api:trigger/...`</br> <br></br><br>**STORAGES:**<br>Added `global:store`</br><br>Updated `data_api:store`</br> |
| `1.21_v1.9.1` | `Jul-24th-2025` | Updated to Minecraft `1.21.7` |
| `1.21_v1.9.2` | `Jul-30th-2025` | Updated to Minecraft `1.21.8` |
| `1.21_v1.9.3` | `Oct-4th-2025` | **FUNCTIONS:**</br><br>Updated `modify_data`</br> <br></br><br>**SETTINGS:**</br><br>Updated `debug_mode`</br> |
| `1.21_v1.9.4` | `Oct-25th-2025` | Updated to Minecraft `1.21.9` |
| `1.21_v1.9.5` | `Nov-30th-2025` | Updated to Minecraft `1.21.10` |
| `1.21_v1.9.6` | `Jan-10th-2026` | **MISC:**<br>Optimized code</br> <br></br><br>**NBT TAGS:**</br><br>Updated `item_command_data`</br> <br></br><br>**OBJECTIVES:**</br><br>Updated `set.light`</br> <br></br><br>**PREDICATES:**</br><br>Updated `trigger` predicates</br> |
| `1.21_v1.9.7` | `Jan-31st-2026` | **MISC:**<br>Updated to Minecraft `1.21.11`</br> <br></br><br>**PREDICATES:**</br><br>Moved `data_api:effects/...` to `minecraft:effects/...`</br><br>Updated `flags/...`</br> |
</details>



<br></br>
<br></br>