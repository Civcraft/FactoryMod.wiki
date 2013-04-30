##What is FactoyMod?

FactoryMod is a serverside minecraft mod that enables the creation of specialized crafting machines that can consume and produce any goods or enchantments desired. It is motivated by a desire to complixify the Minecraft technology tree. It adds the following elements to minecraft gameplay:

-  A form of [**Capitol Goods**](http://en.wikipedia.org/wiki/Capital_good) where communal investment in a factory can benefit an entire community.
-  **Permanence of capitol** in factories since they cannot be moved. This creates a substantial cost for people to move away from each other, forcing cooperation (or subjugation) between neighbors.
-  A **custom tech tree** which can also be dynamically modified, making it so that high level technologies can be made extremely hard to get.
-  A **endgame resource sink** in that high level recipes require maintenance to keep factories in a state of good repair.
-  The possibility of **using alternatives to XP for enchanting.**

##Tutorial

###[Click here for an image based guide.](http://imgur.com/a/LW3S8)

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

##Tech Tree


[Metal Technology Tree](http://i5.minus.com/icCS9JiuiXspg.png)

[Tools and Armor Tree](http://i5.minus.com/id7CLyNBNGLwy.png)

[Food Technology Tree](http://i.minus.com/ief4cyQuXeImp.png)

[Enchanting Technology Tree](http://i3.minus.com/iGtDhT0cp18SQ.png)

[Enchanting Tree](http://i.minus.com/iHQb9MD1hucCX.png)

[Entire Tree](http://i.minus.com/iLNBKfw3ssbIf.png)

Legend:

-  Octagons as physical factory buildings, squares are the recipes they contain.
-  White recipes are used once to upgrade to the recipes they point to.
-  'I:' is an input used in the recipe
-  'U:' is an an item that receives the enchantments listed, only one Upgraded item can be used in each production cycle
-  'O:' is the output of the recipe
-  'E:' is the enchantments applied with accompanying probability, probabilities of multiple enchantments are independent
-  'F:' is the fuel the factory uses
-  'M:' (for a recipe) is the maintenance cost of the recipe, every month this cost will have to be paid to keep the factory functional if it has this recipe. 
-  'M:' (for a factory) is the maintenance material required to maintain the factory

[Here is the 4300 (!) line config file.](https://github.com/gmlaxfanatic/FactoryMod/blob/master/config.yml) 