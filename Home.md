1.  [What is FactoryMod?](#what-is-factorymod)
1.  [Summary of Current Iteration](#summary-of-factorymod-configuration-20)
1.  [Tutorial](#tutorial)
1.  [Description of a Factory](#factories)
1.  [Description of a Recipe](#recipes)
1.  [Crafting Control](#crafting-recipes)
1.  [Redstone Control](#redstone-control)
1.  [Printing Presses](#printing-presses)
1.  [Nether Factories](#nether-factories)
1.  [Reset Factory](#reset-factories)
1.  [General Compactor](#general-compactors)
1.  [List of Current Factories and Recipes](#factory-list)

##What is FactoryMod?

FactoryMod is a serverside minecraft mod that enables the creation of specialized crafting machines that can consume and produce any goods or enchantments desired. It is motivated by a desire to complexify the Minecraft technology tree. It adds the following elements to Minecraft gameplay:

-  A form of [**Capital Goods**](http://en.wikipedia.org/wiki/Capital_good) where communal investment in a factory can benefit an entire community.
-  **Permanence of capital** in factories since they cannot be moved. This creates a substantial cost for people to move away from each other, forcing cooperation (or subjugation) between neighbors.
-  A **custom tech tree** which can also be dynamically modified, making it so that high level technologies can be made extremely hard to get.
-  An **endgame resource sink** since factories require repairing to keep functional.
-  The possibility of **using alternatives to XP for enchanting.**

##Summary of FactoryMod Configuration 2.0

A factory and recipe list can be found [here](#factory-list). It contains the following features.

1.  There are efficient factories for stone, charcoal, iron, gold and diamond production.
1.  There are efficient factories for all iron, gold and diamond tools and armor. Gold factories produce items with unbreaking III and a variety of other enchantments of a more utilitarian variety, search [the config](/blob/master/config.yml) for detailed information.
1.  There is an efficient factory for crafted foods and one for cooked meat.
1.  There are factories for the efficient dyeing of natural wool, glass and clay colors.
1.  There are efficient factories for producing Redstone mechanism

[Click here](#factory-list) for more details.

##Tutorial

###[Here is a video tutorial of the mod.](https://www.youtube.com/watch?v=hA-7g1q7gsk&feature=youtu.be) The in game mechanics remain the same, but the factories and recipes may have changed, so look [here](#factory-list) for that information.

![](http://i.imgur.com/3ZKjQMH.png?1)

1.  Place a furnace, crafting table and chest in a line like above (the chest and furnace positions may be switched).
2.  Insert the **exact** amount of materials required for the factory into the chest, shown in [the factory list](#factory-list).
3.  Use left click the crafting table while holding the **stick**. By poking it you have created a factory.
4.  Left click on the crafting table with a stick to cycle through the recipes available to the factory.
5.  Left click on the chest while holding a stick to see a summary of the currently selected recipe.
6.  Place the required materials for the recipe into the chest.
7.  Fill up the furnace with the fuel the factory requires.
8.  Left click the furnace while holding a stick to turn on the factory.
9.  Wait for your wonderfully manufactured goods to be produced and placed in the chest. If you want to cancel production left click the furnace while holding a stick, if you want to check on the status of production left click on the chest holding a stick.

## Factories
Factories are constructed by placing a chest, a crafting table and a furnace sequentially, placing the **exact** number of items needed to build the factory into the chest, and then left clicking the crafting table with a stick. A factory will have several base recipes, including a repair recipe.

It is possible that they will have upgrade recipes, although Civcraft's current configuration does not have any. Upgrade recipes upgrade the factory by enabling additional recipes to be produced.

### Fuel
A factory requires fuel to be placed in its furnace before it can run. Each factory requires a single type of fuel to operate. Most factories require charcoal to operate and will consume one charcoal every 2 seconds.
###Factory Destruction and Permissions
When any of the three blocks which make up the factory are destroyed the factory becomes nonfunctional, however even after all three of the blocks have been removed the factory remembers its location and can be rebuilt by placing the appropriate blocks in their original positions. Use of a factory is restricted to individuals who have citadel permissions to the blocks they are interacting with. In order to take control of someone else's factory the blocks composing the factory must be broken and replaced with blocks reinforced by you; this in effect transfers ownership of the factory.
###Factory Repair and Removal
Factories can break down over time becoming nonfunctional and eventually disappearing altogether. A factory starts at 100% health and degrades over time (currently over the course of 28 days) to 0% health. Upon reaching 0% health the factory becomes nonfunctional and will be removed in 14 days unless it is repaired. Each factory has a repair recipe which will repair the factory (typically repairing a factory from 0-100% costs approximately 1/10th the original cost of the factory). Destroying any one of the blocks of a factory will immediately reduce its health to 0%, requiring that the block be replaced and the factory repaired within 14 days or it will be removed.
###Redstone Control of Factories
Factories can be setup so that they can be controlled via a redstone input, [see this page for more information](Redstone-Control).

## Recipes
### Inputs
Items consumed upon completion of the recipe, excess can exist in the chest and the recipe will still function. Left clicking on the furnace will tell you what additional items are needed in the chest to use that recipe, if everything is in the chest the recipe will start.
### Repairs
Items consumed to repair the factory one unit, when a recipe with repairs is used as many multiples as possible of the repair materials will be consumed to repair the factory as much as possible to 100% health.
### Outputs
Items produced by the recipe.
### Enchantments
Enchantments are added to all of the upgrades and outputs where appropriate. Each particular type and level of an enchantment has a particular probability. The probability that any two enchantments are applied is independent.

## Crafting Recipes

Vanilla crafting recipes can be disabled and new crafting recipes can be enabled via the config file.

### Currently Enabled:
1. Exp Bottle to Emerald (3x3 grid of Exp Bottles for 1 Emerald)
1. Emerald to Exp Bottle (1 Emerald for 9 Exp Bottles)

### Currently Disabled:
1. [Chiseled Stone Brick](http://minecraft.gamepedia.com/Chiseled_Stone_Bricks)
1. [Mossy Stone Brick](http://minecraft.gamepedia.com/Mossy_Stone_Bricks)
1. [Cracked Stone Brick](http://minecraft.gamepedia.com/Cracked_Stone_Bricks)
1. [Moss Stone](http://minecraft.gamepedia.com/Moss_Stone)

## Redstone Control

Factories can be controlled with redstone. See [Redstone Control](Redstone-Control).

##Printing Presses 

Printing Presses are a unique type of factory which allows for mass produced and watermarked books and phamphlets. [Read here for more details](Printing-Press)

##Nether Factories
The nether factory allows transportation of a player to the nether.
[Read here for more details](Nether-Factory)

##General Compactors
The compactor allows compression and decompression of materials for easier transportation (turning whole stacks into a single lored item). [Read here for more details](Compactor)

##Reset Factories
The reset factory allows the resetting of the Minecraft repair counter for tools, weapons, and armor. Starting with Minecraft 1.8 the cost to repair items began to scale exponentially, quickly making tools irreparable. The repair factory allows these tool repair counters to be reset, such that repairing on the anvil is again possible. It does *not* actually repair tool damage, in spite of the name. [Read here for more details](Reset-Factory)

##Factory List

-  [Enchanting](#enchanting)

-  [Smelting](#smelting)

-  [Mechanisms](#mechanism)

-  [Food](#food)

-  [Equipment](#equipment)

-  [Items](#items)

<h3>
<a name="wiki-enchanting" class="anchor" href="#wiki-enchanting"><span class="octicon octicon-link"></span></a>Enchanting</h3>

<p><strong>Emerald Cauldron</strong> - 192 Emerald Block, 128 Diamond, 256 Iron Ingot</p>

Note that all recipes require stacks of items compacted using the [General Compactor](Compactor).

_Repair_: 20 Emerald Block, 20 Diamond, 30 Iron Ingot

_Recipe 1_:

    84 Emerald Blocks for 
        - 96 Compacted Glass Bottles
        - 256 Compacted Carrots
        - 256 Compacted Sugar Cane
        - 64 Compacted Bread
        - 64 Compacted Grass Blocks
        - 64 Compacted Brown Mushrooms
        - 32 Compacted Cocoa
        - 32 Compacted Melons
        - 16 Compacted Yellow Flower
        - 4 Compacted Oak Saplings
        - 4 Compacted Jungle Saplings
        - 4 Compacted Acacia Saplings
    Using Fuel
        - 1 Charcoal

_Recipe 2_:

    84 Emerald Blocks for 
        - 96 Compacted Glass Bottles
        - 256 Compacted Cacti
        - 192 Compacted Wheat
        - 128 Compacted Pumpkins
        - 64 Compacted Grass
        - 32 Compacted Cocoa
        - 64 Compacted Red Mushrooms
        - 8 Compacted Cooked Fish
        - 4 Compacted Cooked Salmon
        - 8 Compacted Red Rose
        - 4 Compacted Spruce Saplings
        - 4 Compacted Dark Oak Saplings
    Using Fuel
        - 1 Charcoal

_Recipe 3_:

    84 Emerald Blocks for
        - 96 Compacted Glass Bottles
        - 384 Compacted Cookies
        - 256 Compacted Baked Potatoes
        - 256 Compacted Sugar Cane
        - 128 Compacted Pumpkins
        - 64 Compacted Nether Warts
        - 64 Compacted Vines
        - 32 Compacted Melons
        - 64 Compacted Red Mushrooms
        - 16 Compacted Yellow Flower
        - 16 Compacted Grass Blocks
        - 4 Compacted Birch Saplings 
    Using Fuel
        - 1 Charcoal

<p><strong>Diamond Cauldron</strong> - 128 Diamond, 256 Iron Ingot</p>

_Repair_: 10 Diamond, 30 Iron Ingot

_Recipe 1_:

    2 Emerald Blocks for
        - 256 Glass Bottles
        - 512 Carrots
        - 64 Melon Blocks
        - 128 Brown Mushrooms
        - 64 Cocoa
        - 128 Grass Blocks
        - 128 Bread
        - 512 Sugar Cane
        - 32 Yellow Flower
        - 8 Oak Saplings
        - 8 Jungle Saplings
        - 8 Acacia Saplings
    Using Fuel
        - 1 Charcoal

_Recipe 2_:

    2 Emerald Blocks for
        - 256 Glass Bottles
        - 512 Cactus
        - 384 Wheat
        - 256 Pumpkins
        - 128 Grass
        - 64 Cocoa
        - 128 Red Mushrooms
        - 16 Cooked Fish
        - 16 Red Roses
        - 8 Cooked Salmon
        - 8 Spruce Saplings
        - 8 Dark Oak Saplings
    Using Fuel
        - 1 Charcoal

_Recipe 3_:

    2 Emerald Blocks for
        - 256 Glass Bottles
        - 768 Cookies
        - 512 Baked Potatoes
        - 512 Sugar Cane
        - 32 Grass Blocks
        - 256 Pumpkins
        - 128 Nether Wart
        - 128 Vines
        - 128 Red Mushrooms
        - 64 Melon Blocks
        - 32 Yellow Flowers
        - 8 Birch Saplings
    Using Fuel
        - 1 Charcoal

<p><strong>Iron Cauldron</strong> - 224 Iron Ingot</p>

_Repair_: 20 Iron Ingot

_Recipe 1_:

    32 Exp Bottles for
        - 32 Glass Bottles
        - 512 Carrots
        - 256 Cactus
        - 64 Cocoa
        - 64 Melon Blocks
    Using Fuel
        - 1 Charcoal

_Recipe 2_:

    32 Exp Bottles for
        - 32 Glass Bottles
        - 256 Wheat
        - 256 Baked Potatoes
        - 256 Sugar Cane
        - 128 Pumpkins
    Using Fuel
        - 1 Charcoal

_Recipe 3_:

    32 Exp Bottles for
        - 32 Glass Bottles
        - 512 Carrots
        - 256 Baked Potatoes
        - 256 Sugar Cane
        - 64 Melon Blocks
    Using Fuel
        - 1 Charcoal

_Recipe 4_:

    32 Exp Bottles for
        - 32 Glass Bottles
        - 256 Wheat
        - 256 Cactus
        - 64 Cocoa
        - 128 Pumpkins
    Using Fuel
        - 1 Charcoal

_Smaragdus Polisher_ (Bastion Component):

    16 Smaragdus for
         - 16 Emerald Block
    Using Fuel
         - 16 Charcoal

<p><strong>Wood Cauldron</strong> - 1024 Stick</p>

_Repair_: 103 Stick

_Recipe 1_:

    4 Exp Bottles for
        - 2 Ender Pearl, 3 Hay Bale, 4 Glass Bottle
    Using Fuel
        - 40 Charcoal

_Recipe 2_:

    4 Exp Bottles for
        - 16 Ender Stone, 25 Nether Warts, 4 Glass Bottles
    Using Fuel
        - 40 Charcoal

_Recipe 3_:

    4 Exp Bottles for
        - 64 Carrots, 64 Soul Sand, 4 Glass Bottle
    Using Fuel
        - 40 Charcoal

_Recipe 4_:

    4 Exp Bottles for
        - 16 Glowstone, 64 Potatoes, 4 Glass Bottles
    Using Fuel
        - 40 Charcoal

**Mad Scientist Laboratory** - 512 glass bottles, 16 pig eggs, 16 squid eggs, 16 horse eggs, 16 villager eggs, 1 silk touch enchantment book

Burns emeralds instead of charcoal - magic required.

	16 Pigman eggs for 16 Villager eggs, 16 Pig eggs

	8 Zombie eggs for 16 Villager eggs, 512 Rotten flesh

	8 Skeleton eggs for 16 Zombie eggs, 256 bones, 64 blaze powder

	8 Creeper eggs for 16 Skeleton eggs, 32 Blaze powder, 16 TNT, 32 Lime wool

	4 Witch eggs for 16 Villager eggs, 16 Ghasts' tears

	4 Spider eggs for 16 Squid eggs, 16 Cow eggs, 256 Spider eyes

	8 Cave spider eggs for 16 Spider eggs, 128 Poisonous potatoes, 256 Spider eyes

    4 Ghast eggs for 8 Ghast Tears, 64 Fire Charges, 4 Dispensers, 256 White Carpets, 4 Furnaces, 256 Charcoal, 4 Villager Eggs

<h3>
<a name="wiki-smelting" class="anchor" href="#wiki-smelting"><span class="octicon octicon-link"></span></a>Smelting</h3>

<p><strong>Charcoal Burner</strong> - 600 Charcoal</p>

<pre><code>512 Charcoal for 256 Oak Wood using 12 Charcoal

512 Charcoal for 256 Spruce Wood using 12 Charcoal

512 Charcoal for 256 Birch Wood using 12 Charcoal

512 Charcoal for 256 Jungle Wood using 12 Charcoal

512 Charcoal for 256 Acacia Wood using 12 Charcoal

512 Charcoal for 256 Coal using 12 Charcoal
</code></pre>

<p><strong>Sand Smelter</strong> - 2048 Sand, 256 Charcoal</p>

<pre><code>768 Glass for 256 Sand using 24 Charcoal

384 Sandstone for 512 Sand using 16 Charcoal

768 Glass panes for 192 Glass using 16 Charcoal

768 bottles for 256 Sand using 32 Charcoal

64 Red Sand for 64 Sand using 8 Charcoal

756 Glass for 512 Sandstone using 3 Charcoal

</code></pre>

<p><strong>Ore Smelter</strong> - 512 Coal, 384 Iron Ingot, 192 Gold Ingot, 96 Diamond</p>

<pre><code>384 Coal for 128 Coal Ore using 6 Charcoal

224 Iron Ingot for 128 Iron Ore using 6 Charcoal

224 Gold Ingot for 32 Gold Ore using 2 Charcoal

48 Diamond for 16 Diamond Ore using 1 Charcoal

1 Base for 16 Diamond Ore, 32 Redstone Ore using 1 Charcoal
</code></pre>

<p><strong>Fancy Ore Smelter</strong> - 1536 Lapis Lazuli, 1152 Redstone, 576 Netherquartz</p>

<pre><code>512 Lapis Lazuli for 32 Lapis Lazuli Ore using 3 Charcoal

1024 Redstone for 128 Redstone Ore using 8 Charcoal

192 Netherquartz for 64 Netherquartz Ore using 3 Charcoal

4 Walls for 8 Lapis Ore, 32 Cracked Stone Brick using 1 Charcoal
</code></pre>

<p><strong>Kiln</strong> - 1280 Clay Blocks, 256 Charcoal</p>

<pre><code>1024 Hardened Clay for 512 Clay Blocks using 16 Charcoal

1024 Brick items for 128 Clay Blocks using 16 Charcoal

64 Flowerpot for 16 Clay Blocks using 2 Charcoal
</code></pre>

<p><strong>Netherbrick Factory</strong> - 2048 Netherrack, 256 Charcoal</p>

<pre><code>256 Netherbrick Blocks for 512 Netherrack using 16 Charcoal
</code></pre>

<p><strong>Fancy Stone Brick Smelter</strong> - 512 Stone Brick, 256 Lapis Lazuli</p>

<pre><code>64 Cracked Stone Brick for 64 Stone Brick, 32 Lapis Lazuli, 64 Flint using 32 Charcoal

64 Mossy Stone Brick for 64 Stone Brick, 32 Lapis Lazuli, 64 Vine using 32 Charcoal

64 Chiseled Stone Brick for 64 Stone Brick, 32 Lapis Lazuli, 64 Gravel using 32 Charcoal

1 Flooring for 64 Nether Brick, 32 Clay Ball using 1 Charcoal

64 Prismarine for 128 Prismarine Shard

64 Dark Prismarine for 256 Prismarine, 32 Ink Sacs

64 Prismarine Bricks for 288 Prismarine Shard

16 Sea Lantern for 32 Prismarine Shard, 64 Prismarine Crystals


</code></pre>

<p><strong>Stone Smelter</strong> - 2048 Stone</p>

<pre><code>854 Stone for 640 Cobblestone using 40 Charcoal
</code></pre>




<h2>
<a name="wiki-mechanism" class="anchor" href="#wiki-mechanism"><span class="octicon octicon-link"></span></a>Mechanism</h2>
<p><strong>Printing Press</strong> -  256 Redstone, 20 Pistons, 64 Netherquartz, 60 Iron Block, 20 Gold Pressure Plate</p>

<pre><code> Variable-cost recipes based on input items:
* Set plates
* Print books
* Print pamphlets
* Print security notes
</code></pre>
**[See documentation for details](Printing-Press)**

<br>
<br>


<p><strong>Basic Redstone Mechanism Factory</strong> - 960 Redstone, 576 Stone, 256 Netherquartz, 512 Sticks, 128 Glass</p>

<pre><code>256 Redstone Torches for 128 Redstone, 128 Sticks for 1 Charcoal

96 Redstone Repeaters for 128 Redstone, 128 Stone for 1 Charcoal

32 Comparators for 32 Redstone, 128 Stone, 24 Netherquartz for 1 Charcoal

32 Daylight Sensor for 8 Chests, 64 Netherquartz, 64 Glass for 1 Charcoal
</code></pre>

<p><strong>Advanced Redstone Mechanism Factory</strong> - 960 Redstone, 256 Glowstone, 72 Chests, 576 Iron Ingot, 64 Slimeball, 64 Diamond</p>

<pre><code>64 Noteblocks for 32 Redstone, 48 Chests for 1 Charcoal

64 Dispensers for 32 Redstone, 320 Cobblestone, 128 String, 4 Chests for 1 Charcoal

128 Redstone Lamps for 256 Redstone, 128 Glowstone for 1 Charcoal

128 Pistons for 48 Redstone, 320 Cobblestone, 128 Iron Ingot, 32 Chests for 1 Charcoal

32 Sticky Pistons for 12 Redstone, 32 Iron Ingot, 8 Chests, 16 Slimeballs for 1 Charcoal

64 Hoppers for 32 Chests, 192 Iron ingots, using 1 Charcoal

64 Jukeboxes for 32 Chests, 48 diamonds, using 1 Charcoal

</code></pre>

<h3>
<a name="wiki-food" class="anchor" href="#wiki-food"><span class="octicon octicon-link"></span></a>Food</h3>

<p><strong>Bakery</strong> - 512 Baked Potato, 1024 Cookie, 256 Bread, 192 Pumpkin Pie</p>

<pre><code>384 Baked Potato for 192 Potato using 12 Charcoal

2048 Cookie for 256 Wheat, 128 Cocoa using 12 Charcoal

256 Bread for 384 Wheat using 12 Charcoal

24 Cake, 18 Bucket for 36 Sugar, 13 Egg, 54 Wheat, 18 Milk Bucket using 12 Charcoal

256 Pumpkin Pie for 192 Sugar, 192 Eggs, 192 Pumpkin using 12 Charcoal
</code></pre>

<p><strong>Grill</strong> - 192 Cooked Chicken, 16 Cooked Fish, 16 Cooked Salmon, 160 Grilled Pork, 64 Cooked Beef</p>

<pre><code>128 Cooked Chicken for 64 Raw Chicken using 3 Charcoal

256 Cooked Fish for 64 Raw Fish using 3 Charcoal

128 Grilled Pork for 64 Pork using 3 Charcoal

128 Cooked Beef for 64 Raw Beef using 3 Charcoal

128 Cooked Salmon for 64 Raw salmon using 3 Charcoal

32 Rations for 256 Wheat, 32 Bowls using 1 Charcoal
</code></pre>

<h3>
<a name="wiki-equipment" class="anchor" href="#wiki-equipment"><span class="octicon octicon-link"></span></a>Equipment</h3>

<p><strong>Diamond Axe Smithy</strong> - 64 Diamond</p>

<pre><code>30 Diamond Axe for 15 Diamond using 8 Charcoal
</code></pre>

<p><strong>Diamond Boots Smithy</strong> - 160 Diamond</p>

<pre><code>15 Diamond Boots for 20 Diamond using 10 Charcoal
</code></pre>

<p><strong>Diamond Chestplate Smithy</strong> - 320 Diamond</p>

<pre><code>15 Diamond Chestplate for 40 Diamond using 20 Charcoal
</code></pre>

<p><strong>Diamond Helmet Smithy</strong> - 192 Diamond</p>

<pre><code>15 Diamond Helmet for 25 Diamond using 13 Charcoal
</code></pre>

<p><strong>Diamond Hoe Smithy</strong> - 32 Diamond</p>

<pre><code>30 Diamond Hoe for 10 Diamond using 5 Charcoal
</code></pre>

<p><strong>Diamond Leggings Smithy</strong> - 256 Diamond</p>

<pre><code>15 Diamond Leggings for 35 Diamond using 18 Charcoal
</code></pre>

<p><strong>Diamond Pickaxe Smithy</strong> - 96 Diamond</p>

<pre><code>15 Diamond Pickaxe for 15 Diamond using 8 Charcoal
</code></pre>

<p><strong>Diamond Spade Smithy</strong> - 48 Diamond</p>

<pre><code>15 Diamond Spade for 5 Diamond using 3 Charcoal
</code></pre>

<p><strong>Diamond Sword Smithy</strong> - 80 Diamond</p>

<pre><code>15 Diamond Sword for 10 Diamond using 5 Charcoal
</code></pre>

<p><strong>Gold Axe Smithy</strong> - 64 Gold Ingot</p>

<pre><code>30 Gold Axe for 15 Gold Ingot using 8 Charcoal
</code></pre>

<p><strong>Gold Boots Smithy</strong> - 160 Gold Ingot</p>

<pre><code>15 Gold Boots for 20 Gold Ingot using 10 Charcoal
</code></pre>

<p><strong>Gold Chestplate Smithy</strong> - 320 Gold Ingot</p>

<pre><code>15 Gold Chestplate for 40 Gold Ingot using 20 Charcoal
</code></pre>

<p><strong>Gold Helmet Smithy</strong> - 192 Gold Ingot</p>

<pre><code>15 Gold Helmet for 25 Gold Ingot using 13 Charcoal
</code></pre>

<p><strong>Gold Hoe Smithy</strong> - 32 Gold Ingot</p>

<pre><code>30 Gold Hoe for 10 Gold Ingot using 5 Charcoal
</code></pre>

<p><strong>Gold Leggings Smithy</strong> - 256 Gold Ingot</p>

<pre><code>15 Gold Leggings for 35 Gold Ingot using 18 Charcoal
</code></pre>

<p><strong>Gold Pickaxe Smithy</strong> - 96 Gold Ingot</p>

<pre><code>15 Gold Pickaxe for 15 Gold Ingot using 8 Charcoal
</code></pre>

<p><strong>Gold Spade Smithy</strong> - 48 Gold Ingot</p>

<pre><code>15 Gold Spade for 5 Gold Ingot using 3 Charcoal
</code></pre>

<p><strong>Gold Sword Smithy</strong> - 80 Gold Ingot</p>

<pre><code>15 Gold Sword for 10 Gold Ingot using 5 Charcoal
</code></pre>

<p><strong>Iron Axe Smithy</strong> - 64 Iron Ingot</p>

<pre><code>30 Iron Axe for 15 Iron Ingot using 8 Charcoal
</code></pre>

<p><strong>Iron Boots Smithy</strong> - 160 Iron Ingot</p>

<pre><code>15 Iron Boots for 20 Iron Ingot using 10 Charcoal
</code></pre>

<p><strong>Iron Chestplate Smithy</strong> - 320 Iron Ingot</p>

<pre><code>15 Iron Chestplate for 40 Iron Ingot using 20 Charcoal
</code></pre>

<p><strong>Iron Helmet Smithy</strong> - 192 Iron Ingot</p>

<pre><code>15 Iron Helmet for 25 Iron Ingot using 13 Charcoal
</code></pre>

<p><strong>Iron Hoe Smithy</strong> - 32 Iron Ingot</p>

<pre><code>30 Iron Hoe for 10 Iron Ingot using 5 Charcoal
</code></pre>

<p><strong>Iron Leggings Smithy</strong> - 256 Iron Ingot</p>

<pre><code>15 Iron Leggings for 35 Iron Ingot using 18 Charcoal
</code></pre>

<p><strong>Iron Pickaxe Smithy</strong> - 96 Iron Ingot</p>

<pre><code>15 Iron Pickaxe for 15 Iron Ingot using 8 Charcoal
</code></pre>

<p><strong>Iron Spade Smithy</strong> - 48 Iron Ingot</p>

<pre><code>15 Iron Spade for 5 Iron Ingot using 3 Charcoal
</code></pre>

<p><strong>Iron Sword Smithy</strong> - 80 Iron Ingot</p>

<pre><code>15 Iron Sword for 10 Iron Ingot using 5 Charcoal
</code></pre>

<h3>
<a name="wiki-items" class="anchor" href="#wiki-items"><span class="octicon octicon-link"></span></a>Items</h3>




<p><strong>Animal husbandry</strong> -64 Iron block, 64 Hay Bales, 64 Golden Apples, 16 Slimeballs
<pre><code>8 Saddles for 64 White Wool, 64 Leather, 16 Diamonds using 10 Charcoal

1 Diamond Horse Armor for 64 Diamonds using 10 Charcoal

1 Iron Horse Armor for 64 Iron using 10 Charcoal

1 Gold Horse Armor for 64 Gold using 10 Charcoal

8 Leads for 16 String, 4 Slimeballs using 10 Charcoal

4 Donkey Double Chests for 8 Ender Chests, 4 Saddles using using 10 Charcoal

</code></pre>



<p><strong>Carpentry factory</strong> - 384 Paper, 128 Chests, 128 Leather
<pre><code>256 Fences for 12 Chest using 8 Charcoal

24 boats for 8 chests using 8 Charcoal

64 Signs for 8 Chests using 8 Charcoal

256 Ladders for 8 Chests using 8 Charcoal

256 Trap doors for 48 Chests using 8 Charcoal

64 Item Frames for 48 Leather, 8 Chests using 16 Charcoal

64 bookshelves for 192 Paper, 48 Leather, 8 Chests using 16 Charcoal

1 Framing for 64 Chests, 4 Iron Blocks using 1 Charcoal

</code></pre>


<p><strong>Rail Factory</strong> - 320 Iron Ingot, 128 Stick, 192 Gold Ingot, 32 Redstone</p>

<pre><code>576 Rail for 128 Iron Ingot, 16 Stick using 1 Charcoal

128 Powered Rail for 72 Gold Ingot, 8 Redstone, 8 Stick using 1 Charcoal

32 Detector Rail for 18 Iron ingot, 2 Redstone Dust using 1 Charcoal

32 Activator Rail for 18 Iron ingot, 2 Redstone Dust, 8 Sticks using 1 Charcoal

27 Minecarts 64 Iron Ingots using 1 Charcoal


</code></pre>

------------
<p><strong>Iron Forge</strong> - 1152 Iron Ingot</p>

<pre><code>18 Shears for 18 Iron Ingot using 4 Charcoal

16 Anvils for 256 Iron Ingot using 32 Charcoal

64 Tripwire Hooks for 16 Iron Ingot using 8 Charcoal

64 Buckets for 96 Iron Ingot using 16 Charcoal

256 Iron Bars for 24 Iron Ingot using 16 Charcoal

18 Iron Doors for 54 Iron Ingot using 8 Charcoal

18 Flint and steel for 9 Iron Ingot using 4 Charcoal

1 Gearbox for 4 Iron Block and 8 Gold Ore
</code></pre>



<p><strong>Explosives Factory</strong> - 384 Gunpowder, 384 Sand, 64 Blaze powder </p>

<pre><code>64 TNT for 128 Gunpowder, 128 Sand using 64 Charcoal

32 Eyes of Ender for 32 Ender Pearl, 16 Blaze Powder

128 Fire Charges for 16 Gunpowder, 16 Blaze powder using 1 Charcoal

8 Silicon Tetranitratobihydrotrioxycarbon for 8 Gunpowder, 32 Quartz, 32 Podzol, 8 Coal Block, 2 Water Buckets using 1 Charcoal

</code></pre>

<p><strong>Bio Lab</strong> - 512 Oak Saplings, 512 Grass Blocks  </p>

<pre><code>64 Spruce Saplings for 64 Oak Saplings using 32 Charcoal

64 Birch Saplings for 64 Oak Saplings using 32 Charcoal

64 Jungle Saplings for 64 Oak Saplings using 32 Charcoal

64 Acacia Saplings for 64 Oak Saplings using 32 Charcoal

64 Dark Oak Saplings for 64 Oak Saplings using 32 Charcoal

64 Grassless Dirt for 64 Grass Blocks using 8 Charcoal

64 Podzol for 64 Grass Blocks using 8 Charcoal

4 Sunflowers for 8 Dandelions and 8 Sugar Cane using 1 Charcoal

4 Lilacs for 8 Poppies and 8 Oak Saplings using 1 Charcoal

4 Double Tall Grass for 16 Grass using 1 Charcoal

4 Large Ferns for 16 Grass using 1 Charcoal

4 Allium for 8 Poppies and 8 Blue Orchid using 1 Charcoal

4 Rose Bushes for 8 Poppies and 8 Cactus using 1 Charcoal

4 Peonies for 8 Poppies and 8 Oak Leaves using 1 Charcoal
</code></pre>
----------------------------
<p><strong>Crystallisation Factory</strong> - 2048 Ice, 256 Charcoal</p>

<pre><code>576 Packed Ice for 576 Ice using 1 Charcoal

8 Pure Ice for 512 Compact Ice, 32 Leather using 1 Charcoal

</code></pre>
------------

<p><strong>Aspect Factory</strong> - 1536 Nether Brick, 1152 Redstone, 576 Nether Quartz </p>

<pre><code> 1 "Aspect of TERRA" for 24 Emerald Block, 24 Diamond Block, 8 Gold Ore, 8 Slime Balls, 8 Anvil using  32 Charcoal

1 "Aspect of END" for 256 Ender Pearl, 256 Ender Chests, 1024 End Stone using 26 Charcoal

1 "Aspect of NETHER" for 16 Ghast Tears, 512 Netner Quartz Ore, 512 Glowstone using 26 Charcoal



</code></pre>

<h3>
<a name="wiki-items" class="anchor" href="#wiki-clay-glass"><span class="octicon octicon-link"></span>
</a>Glass and Clay Dying</h3>

<p><strong>Stained Glass Processing</strong> - 20 of each of the following:Lapis Lazuli, Gray Dye, Cocoa, Purple Dye, Dandelion Yellow, Ink Sak, Magenta Dye, Pink Dye, Cyan Dye, Orange Dye, Cactus Green, Bone Meal, Light Gray Dye, Light Blue Dye, Rose Red, Lime Dye, Stained Glass(gray), Stained Glass Plane(Gray) </p>

<pre><code>64 stained colored glass for 64 Stained glass panes, and 4 of the desired dye using 1 Charcoal

1 Objet D'art for 16 of each of the following: Lapis Lazuli, Gray Dye, Cocoa, Purple Dye, Dandelion Yellow, Ink Sak, Magenta Dye, Pink Dye, Cyan Dye, Orange Dye, Cactus Green, Bone Meal, Light Gray Dye, Light Blue Dye, Rose Red, Lime Dye; and 256 Red Sand using 1 Charcoal

</code></pre>


<p><strong>Hardened Clay Processing</strong> - 20 of each of the following:Lapis Lazuli, Gray Dye,  Cocoa, Purple Dye, Dandelion Yellow, Ink Sak, Magenta Dye, Pink Dye, Cyan Dye, Orange Dye, Cactus Green, Bone Meal, Light Gray Dye, Light Blue Dye, Rose Red, Lime Dye, Hardend Clay</p>

<pre><code> 64 Stained Clay for 64 Hardened Clay, and 4 of the desired dye using 1 Charcoal

</code></pre>




<h3>
<a name="wiki-items" class="anchor" href="#wiki-wool"><span class="octicon octicon-link"></span>
</a>Wool Dying</h3>
-------------------------------------------------------------
<p><strong>Black Wool Processing</strong> - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Black Wool</p>

<pre><code>64 Blue Wool for 64 Black Wool, 4 Lapis Lazuli using 1 Charcoal

64 Gray Wool for 64 Black Wool, 4 Gray Dye using 1 Charcoal

64 Brown Wool for 64 Black Wool, 4 Cocoa using 1 Charcoal

64 Purple Wool for 64 Black Wool, 4 Purple Dye using 1 Charcoal

64 Yellow Wool for 64 Black Wool, 4 Dandelion Yellow using 1 Charcoal

64 Magenta Wool for 64 Black Wool, 4 Magenta Dye using 1 Charcoal

64 Pink Wool for 64 Black Wool, 4 Pink Dye using 1 Charcoal

64 Cyan Wool for 64 Black Wool, 4 Cyan Dye using 1 Charcoal

64 Orange Wool for 64 Black Wool, 4 Orange Dye using 1 Charcoal

64 Green Wool for 64 Black Wool, 4 Cactus Green using 1 Charcoal

64 White Wool for 64 Black Wool, 4 Bone Meal using 1 Charcoal

64 Light Gray Wool for 64 Black Wool, 4 Light Gray Dye using 1 Charcoal

64 Light Blue Wool for 64 Black Wool, 4 Light Blue Dye using 1 Charcoal

64 Red Wool for 64 Black Wool, 4 Rose Red using 1 Charcoal

64 Lime Wool for 64 Black Wool, 4 Lime Dye using 1 Charcoal
</code></pre>

<p><strong>Brown Wool Processing</strong> - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Brown Wool</p>

<pre><code>64 Blue Wool for 64 Brown Wool, 4 Lapis Lazuli using 1 Charcoal

64 Gray Wool for 64 Brown Wool, 4 Gray Dye using 1 Charcoal

64 Purple Wool for 64 Brown Wool, 4 Purple Dye using 1 Charcoal

64 Yellow Wool for 64 Brown Wool, 4 Dandelion Yellow using 1 Charcoal

64 Black Wool for 64 Brown Wool, 4 Ink Sack using 1 Charcoal

64 Magenta Wool for 64 Brown Wool, 4 Magenta Dye using 1 Charcoal

64 Pink Wool for 64 Brown Wool, 4 Pink Dye using 1 Charcoal

64 Cyan Wool for 64 Brown Wool, 4 Cyan Dye using 1 Charcoal

64 Orange Wool for 64 Brown Wool, 4 Orange Dye using 1 Charcoal

64 Green Wool for 64 Brown Wool, 4 Cactus Green using 1 Charcoal

64 White Wool for 64 Brown Wool, 4 Bone Meal using 1 Charcoal

64 Light Gray Wool for 64 Brown Wool, 4 Light Gray Dye using 1 Charcoal

64 Light Blue Wool for 64 Brown Wool, 4 Light Blue Dye using 1 Charcoal

64 Red Wool for 64 Brown Wool, 4 Rose Red using 1 Charcoal

64 Lime Wool for 64 Brown Wool, 4 Lime Dye using 1 Charcoal
</code></pre>

<p><strong>Gray Wool Processing</strong> - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Gray Wool</p>

<pre><code>64 Blue Wool for 64 Gray Wool, 4 Lapis Lazuli using 1 Charcoal

64 Brown Wool for 64 Gray Wool, 4 Cocoa using 1 Charcoal

64 Purple Wool for 64 Gray Wool, 4 Purple Dye using 1 Charcoal

64 Yellow Wool for 64 Gray Wool, 4 Dandelion Yellow using 1 Charcoal

64 Black Wool for 64 Gray Wool, 4 Ink Sack using 1 Charcoal

64 Magenta Wool for 64 Gray Wool, 4 Magenta Dye using 1 Charcoal

64 Pink Wool for 64 Gray Wool, 4 Pink Dye using 1 Charcoal

64 Cyan Wool for 64 Gray Wool, 4 Cyan Dye using 1 Charcoal

64 Orange Wool for 64 Gray Wool, 4 Orange Dye using 1 Charcoal

64 Green Wool for 64 Gray Wool, 4 Cactus Green using 1 Charcoal

64 White Wool for 64 Gray Wool, 4 Bone Meal using 1 Charcoal

64 Light Gray Wool for 64 Gray Wool, 4 Light Gray Dye using 1 Charcoal

64 Light Blue Wool for 64 Gray Wool, 4 Light Blue Dye using 1 Charcoal

64 Red Wool for 64 Gray Wool, 4 Rose Red using 1 Charcoal

64 Lime Wool for 64 Gray Wool, 4 Lime Dye using 1 Charcoal
</code></pre>

<p><strong>Light Gray Wool Processing</strong> - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Light Gray Wool</p>

<pre><code>64 Blue Wool for 64 Light Gray Wool, 4 Lapis Lazuli using 1 Charcoal

64 Gray Wool for 64 Light Gray Wool, 4 Gray Dye using 1 Charcoal

64 Brown Wool for 64 Light Gray Wool, 4 Cocoa using 1 Charcoal

64 Purple Wool for 64 Light Gray Wool, 4 Purple Dye using 1 Charcoal

64 Yellow Wool for 64 Light Gray Wool, 4 Dandelion Yellow using 1 Charcoal

64 Black Wool for 64 Light Gray Wool, 4 Ink Sack using 1 Charcoal

64 Magenta Wool for 64 Light Gray Wool, 4 Magenta Dye using 1 Charcoal

64 Pink Wool for 64 Light Gray Wool, 4 Pink Dye using 1 Charcoal

64 Cyan Wool for 64 Light Gray Wool, 4 Cyan Dye using 1 Charcoal

64 Orange Wool for 64 Light Gray Wool, 4 Orange Dye using 1 Charcoal

64 Green Wool for 64 Light Gray Wool, 4 Cactus Green using 1 Charcoal

64 White Wool for 64 Light Gray Wool, 4 Bone Meal using 1 Charcoal

64 Light Blue Wool for 64 Light Gray Wool, 4 Light Blue Dye using 1 Charcoal

64 Red Wool for 64 Light Gray Wool, 4 Rose Red using 1 Charcoal

64 Lime Wool for 64 Light Gray Wool, 4 Lime Dye using 1 Charcoal
</code></pre>

<p><strong>Pink Wool Processing</strong> - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Pink Wool</p>

<pre><code>64 Blue Wool for 64 Pink Wool, 4 Lapis Lazuli using 1 Charcoal

64 Gray Wool for 64 Pink Wool, 4 Gray Dye using 1 Charcoal

64 Brown Wool for 64 Pink Wool, 4 Cocoa using 1 Charcoal

64 Purple Wool for 64 Pink Wool, 4 Purple Dye using 1 Charcoal

64 Yellow Wool for 64 Pink Wool, 4 Dandelion Yellow using 1 Charcoal

64 Black Wool for 64 Pink Wool, 4 Ink Sack using 1 Charcoal

64 Magenta Wool for 64 Pink Wool, 4 Magenta Dye using 1 Charcoal

64 Cyan Wool for 64 Pink Wool, 4 Cyan Dye using 1 Charcoal

64 Orange Wool for 64 Pink Wool, 4 Orange Dye using 1 Charcoal

64 Green Wool for 64 Pink Wool, 4 Cactus Green using 1 Charcoal

64 White Wool for 64 Pink Wool, 4 Bone Meal using 1 Charcoal

64 Light Gray Wool for 64 Pink Wool, 4 Light Gray Dye using 1 Charcoal

64 Light Blue Wool for 64 Pink Wool, 4 Light Blue Dye using 1 Charcoal

64 Red Wool for 64 Pink Wool, 4 Rose Red using 1 Charcoal

64 Lime Wool for 64 Pink Wool, 4 Lime Dye using 1 Charcoal
</code></pre>



<p><strong>White Wool Processing</strong> - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 White Wool</p>

<pre><code>64 Blue Wool for 64 White Wool, 4 Lapis Lazuli using 1 Charcoal

64 Gray Wool for 64 White Wool, 4 Gray Dye using 1 Charcoal

64 Brown Wool for 64 White Wool, 4 Cocoa using 1 Charcoal

64 Purple Wool for 64 White Wool, 4 Purple Dye using 1 Charcoal

64 Yellow Wool for 64 White Wool, 4 Dandelion Yellow using 1 Charcoal

64 Black Wool for 64 White Wool, 4 Ink Sack using 1 Charcoal

64 Magenta Wool for 64 White Wool, 4 Magenta Dye using 1 Charcoal

64 Pink Wool for 64 White Wool, 4 Pink Dye using 1 Charcoal

64 Cyan Wool for 64 White Wool, 4 Cyan Dye using 1 Charcoal

64 Orange Wool for 64 White Wool, 4 Orange Dye using 1 Charcoal

64 Green Wool for 64 White Wool, 4 Cactus Green using 1 Charcoal

64 Light Gray Wool for 64 White Wool, 4 Light Gray Dye using 1 Charcoal

64 Light Blue Wool for 64 White Wool, 4 Light Blue Dye using 1 Charcoal

64 Red Wool for 64 White Wool, 4 Rose Red using 1 Charcoal

64 Lime Wool for 64 White Wool, 4 Lime Dye using 1 Charcoal
</code></pre>


**Bastion Factory** - 64 Silicon Tetranitratobihydrotrioxycarbon, 64 Smaragdus, 8 Flooring, 8 Framing, 8, Gearbox, 8 Base, 32 walls

	32 Bastions for 16 Silicon Tetranitratobihydrotrioxycarbon, 2 Smaragdus, 16 Rations, 1 Flooring, 1 Framing, 1 Gearbox, 1 Base, 4 Walls, 1 Objet d'art using 1 Charcoal