Welcome to the Loot Balls mod wiki!

# LootBalls Features

<!-- TOC -->
* [LootBalls Features](#lootballs-features)
  * [Loot Balls](#loot-balls)
  * [Loot Ball Finder (WIP)](#loot-ball-finder-wip)
    * [Crafting Recipe](#crafting-recipe)
    * [Usage](#usage)
<!-- TOC -->

## Loot Balls
The main focus of this mod is to add poke balls with loot for all existing poké balls in cobblemon.
To see more detailed info about them, take a look at the [Loot Balls documentation](https://github.com/ResistorCat/cobblemon-loot-balls/blob/main/docs/Lootballs.md).

## Loot Ball Finder (WIP)
The **Loot Ball Finder** is a Dowsing-Machine-like tool used to detect **hidden** loot balls.

### Crafting Recipe
![](https://github.com/ResistorCat/cobblemon-loot-balls/blob/main/docs/assets/loot_ball_finder_recipe.png?raw=true)

### Usage
To search for hidden loot balls, `right-click` anywhere with the item
in your hand. This will **scan** a `64x64x64 (2 chunk radius)` area centered in
the player.

There are 4 possible results:
1. If nothing is found, an error sound will play and nothing will happen.
2. If something is detected within 2 chunks, a sound will be played and
a message will be shown in the overlay. The sound will be low.
3. If something is near (16 blocks of distance), a new message will
display in the overlay and the sound will be louder.
4. If something is very near (8 blocks of distance), a new message will
display in the overlay, the sound will be much louder, and a breaking sound
will be played at the position of the loot ball with some particles on it.

> There is a 5-second cool down between uses.


# Loot Balls
<!-- TOC -->
* [Loot Balls](#loot-balls)
  * [Usage](#usage)
    * [Survival / Adventure](#survival--adventure)
    * [Creative (Mapmaking)](#creative-mapmaking)
  * [Sources](#sources)
  * [Loot Tables](#loot-tables)
<!-- TOC -->

## Usage
### Survival / Adventure
In survival/adventure mode, you can get the loot from a loot ball by right-clicking it.
Some loot balls are invisible and will grant bonus loot. It's hard to find hidden loots, but you can craft a special
item for that: The [Loot Ball Finder](https://github.com/ResistorCat/cobblemon-loot-balls/blob/main/docs/Features.md#loot-ball-finder-wip).
### Creative (Mapmaking)
In creative mode, you can obtain loot balls in the `Loot Balls` creative tab.

- **Setup loots**: You can set a loot by `right-clicking` a loot ball **with the item stack in your mainhand**.
  >You can only store up to 1 stack of the same item stack per ball.
- **Hide loots**: You can turn on/off invisible mode by `right-clicking` a loot ball with your **empty hand**.
- **Turn off/on invisible sparks**: You can enable/disable loot ball sparks when the loot ball is hidden. Right-click with
honeycomb in your hand on a hidden loot ball to "wax" it.
  >This only works when the loot ball is hidden (invisible).
- Custom NBT:
  - `LootTable` and `LootTableSeed`: Used to automatically generate loot from loot tables.
  - `Uses`: Indicates the remaining uses of a loot ball. If it reaches 0, the ball is destroyed.
  - `Openers`: NbtList with the uuids of players that already opened the loot ball.
  - `Infinite`: Boolean byte that indicates if the loot ball has infinite uses.
  - `Multiplier`: Float that indicates the bonus loot multiplier for a loot ball. (defaults to 2.0 for natural hidden loot balls)
  - `Items`: Stores the item of the loot ball.

## Sources
- **Natural Generation**: Loot Balls can be generated on all biomes.
  Some specific Loot Balls can be only found in certain biomes and/or under certain conditions.
  >Some loot balls will be generated in **invisible mode** with a 20% chance and will grant **double loot**.

- **Fishing**: Loot Balls can be obtained while fishing.
  > There is a **66% chance** to catch a lootball while **fishing treasures**; this is only when [treasure conditions](https://minecraft.wiki/w/Fishing#Junk_and_treasure) are met!

- **Archaeology**: Loot Balls can be obtained by brushing suspicious sand/gravel.

- **Drops**: Some loot balls can be obtained by breaking some blocks.

- ```Not implemented yet``` **Chests**: Loot Balls can be generated in structures chests.



## Loot Tables

| Implemented | Updated |                              Loot Ball Type                              |   Rarity   |                                    **Source conditions**                                     |                                                                                                                                                                                                                                                                                              **Possible Loot**                                                                                                                                                                                                                                                                                              |
|:-----------:|---------|:------------------------------------------------------------------------:|:----------:|:--------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|    b1.0     | b1.1    | Poké<br/>Citrine<br/>Verdant<br/>Azure<br/>Roseate<br/>Slate<br/>Premier |   Common   |                                             Any                                              |         <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Poké Ball (The same as loot ball)</td><td>1</td><td>20%</td></tr><tr><td>Oran Berry</td><td>4-8</td><td>18%</td></tr><tr><td>Potion</td><td>1-3</td><td>16%</td></tr><tr><td>Ether</td><td>1-3</td><td>13%</td></tr><tr><td>Golden Carrot</td><td>4-8</td><td>11%</td></tr><tr><td>Revive</td><td>2-4</td><td>9%</td></tr><tr><td>Emerald</td><td>10-16</td><td>7%</td></tr><tr><td>Leftovers</td><td>1</td><td>4%</td></tr><tr><td>Exp Candy Xs</td><td>5</td><td>2%</td></tr></tbody></table>          |
|    b1.0     | b1.1    |                                  Safari                                  |   Common   |                                    Only in Savanna biomes                                    |             <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Safari Ball</td><td>1</td><td>16%</td></tr><tr><td>Sun Stone</td><td>1-2</td><td>16%</td></tr><tr><td>Silk Scarf</td><td>1-2</td><td>16%</td></tr><tr><td>Razz Berry</td><td>6-16</td><td>13%</td></tr><tr><td>Nanab Berry</td><td>6-16</td><td>13%</td></tr><tr><td>Pinap Berry</td><td>6-16</td><td>13%</td></tr><tr><td>Lucky Egg</td><td>1</td><td>7%</td></tr><tr><td>Exp Candy Xs</td><td>3</td><td>4%</td></tr><tr><td>Rare Candy</td><td>1</td><td>2%</td></tr></tbody></table>              |
|    b1.0     | b1.1    |                                  Great                                   |  Uncommon  |                                             Any                                              |                <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Great Ball</td><td>1</td><td>18%</td></tr><tr><td>Super Potion</td><td>2-4</td><td>16%</td></tr><tr><td>Max Ether</td><td>1-2</td><td>16%</td></tr><tr><td>Elixir</td><td>1-2</td><td>16%</td></tr><tr><td>Golden Apple</td><td>1-3</td><td>11%</td></tr><tr><td>Max Revive</td><td>2-4</td><td>9%</td></tr><tr><td>Emerald</td><td>16-24</td><td>7%</td></tr><tr><td>Exp Candy S</td><td>1</td><td>4%</td></tr><tr><td>Rare Candy</td><td>1</td><td>4%</td></tr></tbody></table>                 |
|     No      |         |                                   Fast                                   |  Uncommon  |                                     Only in Mesa biomes                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                  Level                                   |  Uncommon  |                                     Only in Strongholds                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|    b1.1     |         |                                   Lure                                   |  Uncommon  |                           - **Fishing**: Frozen/cold ocean biomes                            |                                  <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Lure Ball</td><td>1</td><td>20%</td></tr><tr><td>Ice Stone</td><td>1-2</td><td>20%</td></tr><tr><td>Never Melt Ice</td><td>1-2</td><td>20%</td></tr><tr><td>Deep Sea Scale</td><td>1-2</td><td>13%</td></tr><tr><td>Deep Sea Tooth</td><td>1-2</td><td>13%</td></tr><tr><td>Power Anklet</td><td>1-2</td><td>7%</td></tr><tr><td>Dragon Scale</td><td>1</td><td>4%</td></tr><tr><td>Exp Candy M</td><td>1</td><td>2%</td></tr></tbody></table>                                  |
|     No      |         |                                  Heavy                                   |  Uncommon  |                                Only in Dripstone Caves biome                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                   Love                                   |  Uncommon  |                                  Only in Cherry Grove biome                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                  Friend                                  |  Uncommon  |                                       Only in Villages                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                   Moon                                   |  Uncommon  |                                      Only in End Biomes                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|    b1.1     |         |                                   Heal                                   |  Uncommon  |                          Only in biomes that can generate Villages                           |               <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Heal Ball</td><td>1</td><td>18%</td></tr><tr><td>Paralyze Heal</td><td>3-6</td><td>13%</td></tr><tr><td>Awakening</td><td>3-6</td><td>13%</td></tr><tr><td>Antidote</td><td>3-6</td><td>13%</td></tr><tr><td>Ice Heal</td><td>3-6</td><td>13%</td></tr><tr><td>Burn Heal</td><td>3-6</td><td>13%</td></tr><tr><td>Full Heal</td><td>1-3</td><td>7%</td></tr><tr><td>Max Revive</td><td>1-2</td><td>7%</td></tr><tr><td>Full Restore</td><td>1-2</td><td>2%</td></tr></tbody></table>               |
|     No      |         |                                  Sport                                   |  Uncommon  |                                     Only in Snowy biomes                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                   Park                                   |  Uncommon  |                                    Only in Forest biomes                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                   Net                                    |  Uncommon  |                                   Only in Lush Caves biome                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|    b1.1     |         |                                   Dive                                   |  Uncommon  | - **Fishing**: Deep Ocean biomes<br/>- **Generation**: Ocean biomes between y-levels 0 to 40 |                                     <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Dive Ball</td><td>1</td><td>18%</td></tr><tr><td>Water Stone</td><td>1-2</td><td>18%</td></tr><tr><td>Mystic Water</td><td>1-2</td><td>18%</td></tr><tr><td>Coast Armor Trim Smithing Template</td><td>1-2</td><td>16%</td></tr><tr><td>Tide Armor Trim Smithing Template</td><td>1-2</td><td>13%</td></tr><tr><td>X Special Attack</td><td>2-4</td><td>9%</td></tr><tr><td>Power Lens</td><td>1-2</td><td>9%</td></tr></tbody></table>                                      |
|     No      |         |                                   Nest                                   |  Uncommon  |                                Only in biomes with Bee Nests                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|    b1.0     | b1.1    |                                  Ultra                                   |    Rare    |                                             Any                                              |             <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Ultra Ball</td><td>1</td><td>18%</td></tr><tr><td>Hyper Potion</td><td>3-6</td><td>16%</td></tr><tr><td>Max Elixir</td><td>2-4</td><td>16%</td></tr><tr><td>Max Potion</td><td>1-2</td><td>16%</td></tr><tr><td>Full Restore</td><td>1-2</td><td>11%</td></tr><tr><td>Choice Band</td><td>1</td><td>7%</td></tr><tr><td>Choice Scarf</td><td>1</td><td>7%</td></tr><tr><td>Choice Specs</td><td>1</td><td>7%</td></tr><tr><td>Rare Candy</td><td>3</td><td>4%</td></tr></tbody></table>              |
|    b1.1     |         |                                  Repeat                                  |    Rare    |                         - **Archaeology**: Desert pyramids and wells                         | <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Repeat Ball</td><td>1</td><td>20%</td></tr><tr><td>Soft Sand</td><td>1-2</td><td>20%</td></tr><tr><td>Light Clay</td><td>1-2</td><td>20%</td></tr><tr><td>Dune Armor Trim Smithing Template</td><td>1-2</td><td>13%</td></tr><tr><td>Diamond</td><td>4-16</td><td>9%</td></tr><tr><td>Power Band</td><td>1-2</td><td>9%</td></tr><tr><td>Dragon Fang</td><td>1</td><td>4%</td></tr><tr><td>Wither Skeleton Skull</td><td>1</td><td>2%</td></tr><tr><td>Rare Candy</td><td>1</td><td>2%</td></tr></tbody></table> |
|     No      |         |                                  Timer                                   |    Rare    |                                  Only in Nether Fortresses                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|    b1.1     |         |                                  Luxury                                  |    Rare    |                  - **Drops**: Breaking Budding Amethysts with a rare chance                  |  <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Luxury Ball</td><td>1</td><td>20%</td></tr><tr><td>Shiny Stone</td><td>1-2</td><td>18%</td></tr><tr><td>Amethyst Shard</td><td>32-48</td><td>16%</td></tr><tr><td>Copper Ingot</td><td>32-48</td><td>13%</td></tr><tr><td>Lapis Lazuli</td><td>32-48</td><td>11%</td></tr><tr><td>Iron Ingot</td><td>16-32</td><td>9%</td></tr><tr><td>Gold Ingot</td><td>16-32</td><td>7%</td></tr><tr><td>Diamond</td><td>8-16</td><td>4%</td></tr><tr><td>Netherite Scrap</td><td>2-4</td><td>2%</td></tr></tbody></table>   |
|     No      |         |                                   Dusk                                   |    Rare    |                                   Only in Deep Dark biome                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                  Quick                                   |    Rare    |                                   Only in Bastion Remnants                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                  Dream                                   | Ultra Rare |                         Only in Biomes that can generate End Cities                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|     No      |         |                                  Beast                                   | Ultra Rare |                                      Only in End Biomes                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|    b1.0     | b1.1    |                                  Master                                  | Ultra Rare |               - **Generation**: Any biome<br/>- **Archaeology**: Any structure               |       <table><thead><tr><th>Item</th><th>Quantity</th><th>Chance</th></tr></thead><tbody><tr><td>Enchanted Golden Apple</td><td>8-16</td><td>18%</td></tr><tr><td>Netherite Scrap</td><td>4-8</td><td>18%</td></tr><tr><td>Nether Star</td><td>1</td><td>18%</td></tr><tr><td>Exp Candy S</td><td>10</td><td>13%</td></tr><tr><td>Exp Candy M</td><td>8</td><td>11%</td></tr><tr><td>Rare Candy</td><td>6</td><td>9%</td></tr><tr><td>Exp Candy L</td><td>5</td><td>7%</td></tr><tr><td>Exp Candy Xl</td><td>3</td><td>4%</td></tr><tr><td>Master Ball</td><td>1</td><td>2%</td></tr></tbody></table>       |
|     No      |         |                                 Cherish                                  | Ultra Rare |                                     Reserved for events                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

# Configurations

<!-- TOC -->
* [Configurations](#configurations)
  * [Global configs (server)](#global-configs-server)
  * [Gamerules](#gamerules)
<!-- TOC -->

## Global configs (server)
In the config folder inside your minecraft instance, there is a `lootballs-config.json5` file that has the following options:

> Note: Some configurations only apply when generating new chunks.
- `maxLootBallsPerChunk`: (_Int_) Defaults to `3`. It limits how many loot balls can generate in a chunk. `0` will disable loot ball generation in all worlds. (It's better to use the gamerule for that)
- `minLootBallsPerChunk`: (_Int_) Defaults to `0`. It limits the minimum amount of loot ball generation attempts in a chunk. It must be lower or equal to `maxLootBallsPerChunk`.
- `generationChance`: (_Float_) Defaults to `0.08`. It determines the chance for a loot ball to be generated.
- `naturalLootBallUses`: (_Int_) Defaults to `1`. It determines the number of uses each naturally generated loot ball will have.
- `ignoreLootBallUses`: (_Bool_) Defaults to `false`. When `true`, the remaining uses of a loot ball will be ignored.
- `randomizeAfterUse`: (_Bool_) Defaults to `true`. When `true`, loot balls **with an assigned loot table** (like the natural ones) will grant random loot to each player. If `false`, all players will get the same loot.
- `hiddenChance`: (_Float_ `0.0 <-> 1.0`) Defaults to `0.2`. It determines the probability that a natural loot ball will spawn invisible with the formula.
- `hiddenMultiplier`: (_Float_) Defaults to `2.0`. It determines the bonus loot multiplier for natural loot balls that spawn invisible.
- `doLootBallFishing`: (_Bool_) Enable loot balls from fishing loot tables.
- `doLootBallArchaeology`: (_Bool_) Enable loot balls from archaeology loot tables.
- `doLootBallDrops`: (_Bool_) Enable loot balls from block drops.
- `doLootBallChests`: (_Bool_) Enable loot balls from chest loot tables.

> You can also modify them in-game using **Modmenu** mod!
## Gamerules
> Note: Some gamerules only apply when generating new chunks.
- ```generateLootBalls```: Default to ```true```. It determines if
  Loot Balls will be generated naturally or not.