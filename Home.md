1.  [What is FactoryMod?](https://github.com/gmlaxfanatic/FactoryMod/wiki#what-is-factoymod)
1.  [Summary of Current Iteration](https://github.com/gmlaxfanatic/FactoryMod/wiki#summary-of-factorymod-configuration-20)
1.  [Tutorial](https://github.com/gmlaxfanatic/FactoryMod/wiki#tutorial)
1.  [Description of a Factory](https://github.com/gmlaxfanatic/FactoryMod/wiki#factories)
1.  [Description of a Recipe](https://github.com/gmlaxfanatic/FactoryMod/wiki#recipes)
1.  [Redstone Control](https://github.com/gmlaxfanatic/FactoryMod/wiki#redstone-control)
1.  [Printing Presses](https://github.com/gmlaxfanatic/FactoryMod/wiki#printing-presses)
1.  [List of Current Factories and Recipes](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list)

##What is FactoryMod?

FactoryMod is a serverside minecraft mod that enables the creation of specialized crafting machines that can consume and produce any goods or enchantments desired. It is motivated by a desire to complixify the Minecraft technology tree. It adds the following elements to minecraft gameplay:

-  A form of [**Capital Goods**](http://en.wikipedia.org/wiki/Capital_good) where communal investment in a factory can benefit an entire community.
-  **Permanence of capital** in factories since they cannot be moved. This creates a substantial cost for people to move away from each other, forcing cooperation (or subjugation) between neighbors.
-  A **custom tech tree** which can also be dynamically modified, making it so that high level technologies can be made extremely hard to get.
-  An **endgame resource sink** since factories require repairing to keep functional.
-  The possibility of **using alternatives to XP for enchanting.**

##Summary of FactoryMod Configuration 2.0

A factory and recipe list can be found [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list). It contains the following features.

1.  There are efficient factories for stone, charcoal, iron, gold and diamond production.
1.  There are efficient factories for all iron, gold and diamond tools and armor. Gold factories produce items with unbreaking III and a variety of other enchantments of a more utilitarian variety, search [the config](https://github.com/gmlaxfanatic/FactoryMod/blob/master/config.yml) for detailed information.
1.  There is an efficient factory for crafted foods and one for cooked meat.
1.  There are factories for the efficient dyeing of natural wool colors.

[Click here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for more details.

##Tutorial

###[Here is a video tutorial of the mod.](https://www.youtube.com/watch?v=hA-7g1q7gsk&feature=youtu.be) The in game mechanics remain the same, but the factories and recipes may have changed, so look [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for that information.

![](http://i.imgur.com/3ZKjQMH.png?1)

1.  Place a furnace, crafting table and chest in a line like above (the chest and furnace positions may be switched).
2.  Insert the **exact** amount of materials required for the factory into the chest, shown in [the factory list](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list).
3.  Use left click the crafting table while holding the **stick**. By poking it you have created a factory.
4.  Left click on the crafting table with a stick to cycle through the recipes available to the factory.
5.  Left click on the chest while holding a stick to see a summary of the currently selected recipe.
6.  Place the required materials for the recipe into the chest.
7.  Fill up the furnace with the fuel the factory requires.
8.  Left click the furnace while holding a stick to turn on the factory.
9.  Wait for your wonderfully manufactured goods to be produced and placed in the chest. If you want to cancel production left click the furnace while holding a stick, if you want to check on the status of production left click on the chest holding a stick.

## Factories
Factories are constructed by placing a chest, a crafting table and a furnace sequentially, placing the **exact** number of items needed to build the factory into the chest, and then left clicking the crafting table with a stick. A factory will have several base recipes, often this will include upgrade recipes. Upgrade recipes upgrade the factory by enabling additional recipes to be produced.
### Fuel
A factory requires fuel to be placed in its furnace before it can run. Each factory requires a single type of fuel to operate. Most factories require charcoal to operate and will consume one charcoal every 2 seconds.
###Factory Destruction and Permissions
When any of the three blocks which make up the factory are destroyed the factory becomes nonfunctional, however even after all three of the blocks have been removed the factory remembers its location and can be rebuilt by placing the appropriate blocks in their original positions. Use of a factory is restricted to individuals who have citadel permissions to the blocks they are interacting with. In order to take control of someone else's factory the blocks composing the factory much be broken and replaced with blocks reinforced by you, this in effect transfers ownership of the factory.
###Factory Repair and Removal
Factories can break down over time becoming nonfunctional and eventually disappearing altogether. A factory starts at 100% health and degrades over time (currently over the course of 28 days) to 0% health. Upon reaching 0% health the factory becomes nonfunctional and will be removed in 14 days unless it is repaired. Each factory has a repair recipe which will repair the factory (currently repairing a factory from 0-100% costs 1/10th the original cost of the factory). Destroying any one of the blocks of a factory will immediately reduce its health to 0%, requiring that the block is replaced and the factory repaired within 14 days or it will be removed.
###Redstone Control of Factories
Factories can be setup so that they can be controlled via a redstone input, [see this page for more information](https://github.com/gmlaxfanatic/FactoryMod/wiki/Redstone-Control).

## Recipes
### Inputs
Items consumed upon completion of the recipe, excess can exist in the chest and the recipe will still function. Left clicking on the furnace will tell you what additional items are needed in the chest to use that recipe, if everything is in the chest the recipe will start.
### Repairs
Items consumed to repair the factory one unit, when a recipe with repairs is used as many multiples as possible of the repair materials will be consumed to repair the factory as much as possible without exceeding 100% health.
### Outputs
Items produced by the recipe.
### Enchantments
Enchantments are added to all of the upgrades and outputs where appropriate. Each particular type and level of an enchantment has a particular probability. The probability that any two enchantments are applied is independent.

## Crafting Recipes

Vanilla crafting recipes can be disabled and new crafting recipes can be enabled via the config file. Currently double stone slab blocks and Exp Bottle to emerald recipes are enabled.

## Redstone Control

Factories can be controlled with redstone. See [Redstone Control](https://github.com/gmlaxfanatic/FactoryMod/wiki/Redstone-Control).

##Printing Presses 

Printing Presses are a unique type of factory which allows for mass produced and watermarked books and phamphlets. [Read here for more details](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press)



##Factory List

-  [Enchanting](https://github.com/gmlaxfanatic/FactoryMod/wiki#enchanting)

-  [Smelting](https://github.com/gmlaxfanatic/FactoryMod/wiki#smelting)

- [Mechanisms](https://github.com/gmlaxfanatic/FactoryMod/wiki#mechanism)

-  [Food](https://github.com/gmlaxfanatic/FactoryMod/wiki#food)

-  [Equipment](https://github.com/gmlaxfanatic/FactoryMod/wiki#equipment)

-  [Items](https://github.com/gmlaxfanatic/FactoryMod/wiki#items)

###Enchanting

**Diamond Cauldron** - 50 Diamond

	128 Exp Bottle for 128 Glass Bottle, 96 Carrot, 32 Melon, 256 Cactus, 8 Red Rose, 128 Rotten Flesh, 32 Red Mushroom, 32 Vine, 128 Bread, 32 Grilled Pork using 1 Charcoal

	128 Exp Bottle for 128 Glass Bottle, 64 Nether Wart, 32 Melon, 128 Sugar Cane, 16 Yellow Flower, 128 Rotten Flesh, 64 Brown Mushroom, 32 Vine, 256 Baked Potato, 16 Cooked Chicken using 1 Charcoal

	128 Exp Bottle for 128 Glass Bottle, 128 Wheat, 16 Cocoa, 128 Pumpkin, 256 Cactus, 8 Red Rose, 32 Spider Eye, 16 Red Mushroom, 32 Grass, 16 Cooked Fish using 1 Charcoal

	128 Exp Bottle for 128 Glass Bottle, 64 Nether Wart, 128 Pumpkin, 128 Sugar Cane, 16 Yellow Flower, 32 Spider Eye, 64 Brown Mushroom, 64 Grass, 256 Cookie, 32 Cooked Beef using 1 Charcoal

**Iron Cauldron** - 200 Iron Ingot

	24 Exp Bottle for 24 Glass Bottle, 256 Carrot, 256 Cactus, 256 Bread using 1 Charcoal

	14 Exp Bottle for 14 Glass Bottle, 256 Carrot, 256 Nether Wart, 256 Baked Potato using 1 Charcoal

	42 Exp Bottle for 42 Glass Bottle, 128 Carrot, 64 Cocoa, 64 Pumpkin, 64 Cactus, 64 Bread, 32 Cooked Beef using 1 Charcoal

	42 Exp Bottle for 42 Glass Bottle, 256 Nether Wart, 64 Melon, 64 Sugar Cane, 512 Cookie, 64 Baked Potato, 64 Grilled Pork using 1 Charcoal

**Wood Cauldron** - 1024 Stick

	24 Exp Bottle for 24 Glass Bottle, 1280 Wheat using 1 Charcoal

	24 Exp Bottle for 24 Glass Bottle, 143 Hay Bales using 1 Charcoal

	10 Exp Bottle for 10 Glass Bottle, 1280 Nether Wart using 1 Charcoal

	10 Exp Bottle for 10 Glass Bottle, 1280 Baked Potato using 1 Charcoal

	8 Exp Bottle for 8 Glass Bottle, 1280 Cookie using 1 Charcoal

###Smelting

**Charcoal Burner** - 600 Charcoal

	512 Charcoal for 256 Oak Wood using 12 Charcoal

	512 Charcoal for 256 Spruce Wood using 12 Charcoal

	512 Charcoal for 256 Birch Wood using 12 Charcoal

	512 Charcoal for 256 Jungle Wood using 12 Charcoal

	512 Charcoal for 256 Coal using 12 Charcoal

**Sand Smelter** - 2048 Sand, 256 Charcoal

	768 Glass for 256 Sand using 24 Charcoal

	384 Sandstone for 512 Sand using 16 Charcoal

**Ore Smelter** - 512 Coal, 384 Iron Ingot, 192 Gold Ingot, 96 Diamond

	384 Coal for 128 Coal Ore using 6 Charcoal

	224 Iron Ingot for 128 Iron Ore using 6 Charcoal

	224 Gold Ingot for 32 Gold Ore using 2 Charcoal

	48 Diamond for 16 Diamond Ore using 1 Charcoal

**Fancy Ore Smelter** - 1536 Lapis Lazuli, 1152 Redstone, 576 Netherquartz

	512 Lapis Lazuli for 32 Lapis Lazuli Ore using 3 Charcoal

	1024 Redstone for 128 Redstone Ore using 8 Charcoal

	192 Netherquartz for 64 Netherquartz Ore using 3 Charcoal

**Kiln** - 1280 Clay Blocks, 256 Charcoal

	1024 Hardened Clay for 512 Clay Blocks using 16 Charcoal

	1024 Brick items for 512 Clay Balls using 16 Charcoal

	64 Flowerpot for 64 Clay Balls using 2 Charcoal

**Netherbrick Factory** - 2048 Netherrack, 256 Charcoal

	1024 Netherbrick for 512 Netherrack using 16 Charcoal

**Fancy Stone Brick Smelter** - 512 Stone Brick, 256 Lapis Lazuli

	64 Cracked Stone Brick for 64 Stone Brick, 32 Lapis Lazuli, 64 Flint using 32 Charcoal

	64 Mossy Stone Brick for 64 Stone Brick, 32 Lapis Lazuli, 64 Vine using 32 Charcoal

	64 Chiseled Stone Brick for 64 Stone Brick, 32 Lapis Lazuli, 64 Gravel using 32 Charcoal

**Stone Smelter** - 2048 Stone

	854 Stone for 640 Cobblestone using 40 Charcoal

##Mechanism

**Basic Redstone Mechanism Factory** - 960 Redstone, 576 Stone, 256 Netherquartz, 512 Sticks, 128 Glass

	256 Redstone Torches for 128 Redstone, 128 Sticks for 1 Charcoal

	96 Redstone Repeaters for 128 Redstone, 128 Stone for 1 Charcoal

	32 Comparators for 32 Redstone, 128 Stone, 24 Netherquartz for 1 Charcoal

	32 Daylight Sensor for 8 Chests, 64 Netherquartz, 64 Glass for 1 Charcoal

**Advanced Redstone Mechanism Factory** - 960 Redstone, 256 Glowstone, 72 Chests, 576 Iron Ingot, 128 Slimeballs

	64 Noteblocks for 32 Redstone, 48 Chests for 1 Charcoal

	64 Dispensers for 32 Redstone, 320 Cobblestone, 128 String, 8 Chests for 1 Charcoal

	128 Redstone Lamps for 256 Redstone, 128 Glowstone for 1 Charcoal

	128 Pistons for 48 Redstone, 320 Cobblestone, 128 Iron Ingot, 32 Chests for 1 Charcoal

	128 Sticky Pistons for 48 Redstone, 320 Cobblestone, 128 Iron Ingot, 32 Chests, 128 Slimeballs for 1 Charcoal

###Food

**Bakery** - 512 Baked Potato, 1024 Cookie, 256 Bread

	384 Baked Potato for 192 Potato using 12 Charcoal

	2048 Cookie for 256 Wheat, 128 Cocoa using 12 Charcoal

	256 Bread for 384 Wheat using 12 Charcoal

**Bakery** - 192 Cooked Chicken, 16 Cooked Fish, 160 Grilled Pork, 64 Cooked Beef

	128 Cooked Chicken for 64 Raw Chicken using 3 Charcoal

	128 Cooked Fish for 64 Raw Fish using 3 Charcoal

	128 Grilled Pork for 64 Pork using 3 Charcoal

	128 Cooked Beef for 64 Raw Beef using 3 Charcoal

###Equipment

**Diamond Axe Smithy** - 64 Diamond

	30 Diamond Axe for 15 Diamond using 8 Charcoal

**Diamond Boots Smithy** - 160 Diamond

	15 Diamond Boots for 20 Diamond using 10 Charcoal

**Diamond Chestplate Smithy** - 320 Diamond

	15 Diamond Chestplate for 40 Diamond using 20 Charcoal

**Diamond Helmet Smithy** - 192 Diamond

	15 Diamond Helmet for 25 Diamond using 13 Charcoal

**Diamond Hoe Smithy** - 32 Diamond

	30 Diamond Hoe for 10 Diamond using 5 Charcoal

**Diamond Leggings Smithy** - 256 Diamond

	15 Diamond Leggings for 35 Diamond using 18 Charcoal

**Diamond Pickaxe Smithy** - 96 Diamond

	15 Diamond Pickaxe for 15 Diamond using 8 Charcoal

**Diamond Spade Smithy** - 48 Diamond

	15 Diamond Spade for 5 Diamond using 3 Charcoal

**Diamond Sword Smithy** - 80 Diamond

	15 Diamond Sword for 10 Diamond using 5 Charcoal

**Gold Axe Smithy** - 64 Gold Ingot

	30 Gold Axe for 15 Gold Ingot using 8 Charcoal

**Gold Boots Smithy** - 160 Gold Ingot

	15 Gold Boots for 20 Gold Ingot using 10 Charcoal

**Gold Chestplate Smithy** - 320 Gold Ingot

	15 Gold Chestplate for 40 Gold Ingot using 20 Charcoal

**Gold Helmet Smithy** - 192 Gold Ingot

	15 Gold Helmet for 25 Gold Ingot using 13 Charcoal

**Gold Hoe Smithy** - 32 Gold Ingot

	30 Gold Hoe for 10 Gold Ingot using 5 Charcoal

**Gold Leggings Smithy** - 256 Gold Ingot

	15 Gold Leggings for 35 Gold Ingot using 18 Charcoal

**Gold Pickaxe Smithy** - 96 Gold Ingot

	15 Gold Pickaxe for 15 Gold Ingot using 8 Charcoal

**Gold Spade Smithy** - 48 Gold Ingot

	15 Gold Spade for 5 Gold Ingot using 3 Charcoal

**Gold Sword Smithy** - 80 Gold Ingot

	15 Gold Sword for 10 Gold Ingot using 5 Charcoal

**Iron Axe Smithy** - 64 Iron Ingot

	30 Iron Axe for 15 Iron Ingot using 8 Charcoal

**Iron Boots Smithy** - 160 Iron Ingot

	15 Iron Boots for 20 Iron Ingot using 10 Charcoal

**Iron Chestplate Smithy** - 320 Iron Ingot

	15 Iron Chestplate for 40 Iron Ingot using 20 Charcoal

**Iron Helmet Smithy** - 192 Iron Ingot

	15 Iron Helmet for 25 Iron Ingot using 13 Charcoal

**Iron Hoe Smithy** - 32 Iron Ingot

	30 Iron Hoe for 10 Iron Ingot using 5 Charcoal

**Iron Leggings Smithy** - 256 Iron Ingot

	15 Iron Leggings for 35 Iron Ingot using 18 Charcoal

**Iron Pickaxe Smithy** - 96 Iron Ingot

	15 Iron Pickaxe for 15 Iron Ingot using 8 Charcoal

**Iron Spade Smithy** - 48 Iron Ingot

	15 Iron Spade for 5 Iron Ingot using 3 Charcoal

**Iron Sword Smithy** - 80 Iron Ingot

	15 Iron Sword for 10 Iron Ingot using 5 Charcoal

###Items

**Black Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Black Wool

	64 Blue Wool for 64 Black Wool, 4 Lapis Lazuli using 1 Charcoal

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

**Brown Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Brown Wool

	64 Blue Wool for 64 Brown Wool, 4 Lapis Lazuli using 1 Charcoal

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

**Gray Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Gray Wool

	64 Blue Wool for 64 Gray Wool, 4 Lapis Lazuli using 1 Charcoal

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

**Light Gray Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Light Gray Wool

	64 Blue Wool for 64 Light Gray Wool, 4 Lapis Lazuli using 1 Charcoal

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

**Pink Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 Pink Wool

	64 Blue Wool for 64 Pink Wool, 4 Lapis Lazuli using 1 Charcoal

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

**Rail Factory** - 256 Iron Ingot, 96 Stick, 192 Gold Ingot, 32 Redstone

	528 Rail for 128 Iron Ingot, 32 Stick using 1 Charcoal

	102 Powered Rail for 64 Gold Ingot, 10 Redstone, 10 Stick using 1 Charcoal

**White Wool Processing** - 20 Lapis Lazuli, 20 Gray Dye, 20 Cocoa, 20 Purple Dye, 20 Dandelion Yellow, 20 Ink Sack, 20 Magenta Dye, 20 Pink Dye, 20 Cyan Dye, 20 Orange Dye, 20 Cactus Green, 20 Bone Meal, 20 Light Gray Dye, 20 Light Blue Dye, 20 Rose Red, 20 Lime Dye, 20 White Wool

	64 Blue Wool for 64 White Wool, 4 Lapis Lazuli using 1 Charcoal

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

**Animal Husbandry factory** - 64 Hay Bales, 64 Iron Blocks, 64 Golden Apples

	8 Saddles for 64 White Wool, 64 Leather, 16 Diamonds using 10 Charcoal

	1 Diamond Horse Armor for 64 Diamonds using 10 Charcoal

	1 Iron Horse Armor for 64 Iron using 10 Charcoal

	1 Gold Horse Armor for 64 Gold using 10 Charcoal