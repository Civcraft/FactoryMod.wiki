1.  [What is FactoryMod?](https://github.com/gmlaxfanatic/FactoryMod/wiki#what-is-factoymod)
1.  [Summary of Current Iteration](https://github.com/gmlaxfanatic/FactoryMod/wiki#summary-of-current-iteration-factorymod-12)
1.  [Tutorial](https://github.com/gmlaxfanatic/FactoryMod/wiki#tutorial)
1.  [Description of a Factory](https://github.com/gmlaxfanatic/FactoryMod/wiki#factories)
1.  [Description of a Recipe](https://github.com/gmlaxfanatic/FactoryMod/wiki#recipes)
1.  [List of Current Factories and Recipes](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list)

##What is FactoyMod?

FactoryMod is a serverside minecraft mod that enables the creation of specialized crafting machines that can consume and produce any goods or enchantments desired. It is motivated by a desire to complixify the Minecraft technology tree. It adds the following elements to minecraft gameplay:

-  A form of [**Capitol Goods**](http://en.wikipedia.org/wiki/Capital_good) where communal investment in a factory can benefit an entire community.
-  **Permanence of capitol** in factories since they cannot be moved. This creates a substantial cost for people to move away from each other, forcing cooperation (or subjugation) between neighbors.
-  A **custom tech tree** which can also be dynamically modified, making it so that high level technologies can be made extremely hard to get.
-  A **endgame resource sink** in that high level recipes require maintenance to keep factories in a state of good repair.
-  The possibility of **using alternatives to XP for enchanting.**

##Summary of Current Iteration: FactoryMod 1.2.2

A much simpler form of FactoryMod has been implemented for this round of testing. A factory and recipe list can be found [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list). It contains the following features.

1.  No vanilla recipes were removed
2.  There are efficient factories for all iron or diamond tools and armor. The building costs of these factories are decreased 10-fold from what would be implemented for 2.0 in order to speed up testing.
3.  There are efficient factories for many crafted food items. The building costs of these factories are decreased 10-fold from what would be implemented for 2.0 in order to speed up testing.
4.  To test run an idea from [this post](http://www.reddit.com/r/Civcraft/comments/1dhlnq/proposal_create_xp_bottles_from_food_and/) there are [factories](https://github.com/gmlaxfanatic/FactoryMod/wiki#enchanting) which convert crops to XP bottles. Experience gain has been disabled from all regular sources. XP orbs appear to behave normally but you will not gain experience from them, you will only gain experience when XP bottles are thrown. This is a rough draft of what the final Crop->XP conversion will look like.

The purpose of these changes is to minimize the effect factories have on vanilla playstyle while still achieving the goals set out for factories (outlined on wiki). This is because removing vanilla recipes was glitchy and unfriendly to new users (see ttk's morning updates on this).

The current implementation does not require the use of upgrade recipes, so you simply build [the factory](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for the thing you want to produce.

-  Old FactoryMod 1.1 [tech trees](https://github.com/gmlaxfanatic/FactoryMod/wiki/Old-Tech-Tree)

##Tutorial

###[Here is an outdated image based guide.](http://imgur.com/a/LW3S8) The in game mechanics remain the same, but the factories and recipes have since changed, so look [here](https://github.com/gmlaxfanatic/FactoryMod/wiki#factory-list) for that information.

![](http://i.imgur.com/3ZKjQMH.png?1)

1.  Place a furnace, crafting table and chest in a line like above.
2.  Insert the **exact** amount of materials required for the factory into the chest, either reference the Tech Trees below or this [Factory List](https://github.com/gmlaxfanatic/FactoryMod/wiki/Factory-List) for material costs.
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
A factory requires fuel to be placed in its furnace before it can run. Each factory requires a single type of fuel to operate.
###Factory Destruction and Permissions
When any of the three blocks which make up the factory are destroyed the factory becomes nonfunctional, however even after all three of the blocks have been removed the factory remembers its location and can be rebuilt by placing the appropriate blocks in their original positions. Use of a factory is restricted to individuals who have citadel permissions to the blocks they are interacting with. In order to take control of someone else's factory the blocks composing the factory much be broken and replaced with blocks reinforced by you, this in effect transfers control of the factory.
###Maintenance
Complex factories will breakdown over time. This is a direct result of the recipes which a factory has, different recipes will impose different degradation costs on the factory. Degradation is imposed after set numbers of ticks have past, regardless of the use of the factory or presence of loaded chunks. A factory ceases to function if it degrades to 25% of its optimal condition. Furthermore, the degradation cost of a recipe is directly related to the total number of factories on the map which contain that recipe, so more common recipes will cost more to upkeep (this modifier is calculated with the function 1-0.9^#Recipes).  Once a factory breaks down it must be repaired before any complex recipes can be used, this is accomplished by running a repair recipe.

## Recipes
### Inputs
Items consumed upon completion of the recipe, excess can exist in the chest and the recipe will still function. Left clicking on the furnace will tell you what additional items are needed in the chest to use that recipe, if everything is in the chest the recipe will start.
### Repairs
Items consumed to repair the factory one unit, when a recipe with repairs is used as many multiples as possible of the repair materials will be consumed to repair the factory as much as possible.
### Upgrades
Items that will not be consumed by the recipe and will receive any enchantments from the recipe, only one item is upgrade with each use of a recipe.
### Outputs
Items produced by the recipe.
### Enchantments
Enchantments are added to all of the upgrades and outputs where appropriate. Each particular type and level of an enchantment has a particular probability. The probability that any two enchantments are applied is independent.

### Notes
-  Inputs and upgrades both require items with full durability



##Factory List

###Enchanting

**Diamond Cauldron** - 20 Diamond

	1 Exp Bottle for 1 Glass Bottle, 1 Red Rose, 4 Wheat, 3 Cactus, 1 Pork, 2 Rotten Flesh, 1 Red Mushroom

	1 Exp Bottle for 1 Glass Bottle, 1 Yellow Flower, 4 Potato, 3 Sugar Cane, 1 Raw Chicken, 2 Spider Eye, 1 Brown Mushroom

	1 Exp Bottle for 1 Glass Bottle, 1 Red Rose, 4 Carrot, 3 Melon Block, 1 Raw Beef, 2 Bone, 1 Nether Warts

	1 Exp Bottle for 1 Glass Bottle, 1 Yellow Flower, 4 Cocoa, 3 Pumpkin, 1 Raw Fish, 2 Spider Eye, 1 Brown Mushroom

**Emerald Cauldron** - 20 Emerald

	4 Exp Bottle for 4 Glass Bottle, 1 Red Rose, 4 Wheat, 3 Cactus, 1 Pork, 2 Rotten Flesh, 1 Red Mushroom, 4 Carrot, 3 Melon Block, 1 Raw Beef, 2 Bone, 1 Nether Warts

	4 Exp Bottle for 4 Glass Bottle, 1 Yellow Flower, 4 Potato, 3 Sugar Cane, 1 Raw Chicken, 2 Spider Eye, 1 Red Mushroom, 4 Cocoa, 3 Pumpkin, 1 Raw Fish, 2 Spider Eye, 1 Brown Mushroom

**Wood Cauldron** - 64 Stick

	1 Exp Bottle for 1 Glass Bottle, 30 Wheat

	1 Exp Bottle for 1 Glass Bottle, 30 Carrot

	1 Exp Bottle for 1 Glass Bottle, 30 Potato

	1 Exp Bottle for 1 Glass Bottle, 30 Cocoa

###Food

**Baked Potato Bakery** - 90 Potato

	64 Baked Potato for 45 Potato

**Bread Bakery** - 270 Wheat

	64 Bread for 135 Wheat

**Cooked Beef Bakery** - 90 Raw Beef

	64 Cooked Beef for 45 Raw Beef

**Cooked Chicken Bakery** - 90 Raw Chicken

	64 Cooked Chicken for 45 Raw Chicken

**Cooked Fish Bakery** - 90 Raw Fish

	64 Cooked Fish for 45 Raw Fish

**Cookie Bakery** - 180 Wheat - 90 Cocoa(3)

	512 Cookie for 90 Wheat, 45 Cocoa

**Grilled Pork Bakery** - 90 Pork

	64 Grilled Pork for 45 Pork

###Equipment

**Diamond Axe Smithy** - 22 Diamond

	10 Diamond Axe for 21 Diamond

**Diamond Boots Smithy** - 28 Diamond

	10 Diamond Boots for 28 Diamond

**Diamond Chestplate Smithy** - 56 Diamond

	10 Diamond Chestplate for 56 Diamond

**Diamond Helmet Smithy** - 35 Diamond

	10 Diamond Helmet for 35 Diamond

**Diamond Hoe Smithy** - 14 Diamond

	10 Diamond Hoe for 14 Diamond

**Diamond Leggings Smithy** - 49 Diamond

	10 Diamond Leggings for 49 Diamond

**Diamond Pickaxe Smithy** - 21 Diamond

	10 Diamond Pickaxe for 21 Diamond

**Diamond Spade Smithy** - 7 Diamond

	10 Diamond Spade for 7 Diamond

**Diamond Sword Smithy** - 15 Diamond

	10 Diamond Sword for 14 Diamond

**Iron Axe Smithy** - 22 Iron Ingot

	10 Iron Axe for 21 Iron Ingot

**Iron Boots Smithy** - 28 Iron Ingot

	10 Iron Boots for 28 Iron Ingot

**Iron Chestplate Smithy** - 56 Iron Ingot

	10 Iron Chestplate for 56 Iron Ingot

**Iron Helmet Smithy** - 35 Iron Ingot

	10 Iron Helmet for 35 Iron Ingot

**Iron Hoe Smithy** - 14 Iron Ingot

	10 Iron Hoe for 14 Iron Ingot

**Iron Leggings Smithy** - 49 Iron Ingot

	10 Iron Leggings for 49 Iron Ingot

**Iron Pickaxe Smithy** - 21 Iron Ingot

	10 Iron Pickaxe for 21 Iron Ingot

**Iron Spade Smithy** - 7 Iron Ingot

	10 Iron Spade for 7 Iron Ingot

**Iron Sword Smithy** - 15 Iron Ingot

	10 Iron Sword for 14 Iron Ingot