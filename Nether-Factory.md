# Table of Contents
1. [Introduction](#introduction)
1. [Basic of Nether Factory Travel](#basic-of-nether-factory-travel)
1. [Making the Nether Factory](#making-the-nether-factory)
1. [Making the Aspect Factory](#making the aspect factory)
1. [Total Cost for Making 8 of each Aspect](#total-cost-for-making-8-of-each-aspect)
1. [Cost Scaling Formula](#cost-scaling-formula)
1. [Building the Nether Factory](#building-the-nether-factory)
1. [Controlling Nether Factory Access](#controlling-nether-factory-access)
1. [Limited Access](#limited-access)
1. [Tickets and Passes](#tickets-and-passes)
1. [Public Access](#public-access)


# Introduction
The nether factory allows transportation of a player to the [nether](http://minecraft.gamepedia.com/The_Nether). Traveling through the nether allows for much faster travel compared to the overworld since traveling 1000 blocks within the nether is comparable to traveling 8000 blocks within the overworld (1:8 Ratio).

# Basic of Nether Factory Travel
* Ridable entities (Horses, pigs, minecarts, and the like) can't teleport.
* Pearled players **cannot** be brought into the nether, but they can be brought out of the nether.
* Creating the nether factory in the overworld also creates a teleportation block (An obsidian block) in the nether. It will find an empty y-level in the nether and put it there this isn't quite controllable. 
* Teleport pad must be obsidian
* Destroying and replacing the teleporter pad does not damage the factory
* Teleport pad is self-cleaning to an extent. It will automatically vaporize any blocks three blocks above it every time someone enters. If you want people to die when they arrive for some reason you can have water or lava immediately flow in again from the side, or a cobblestone generator. There are probably evil uses for this property but it would be very expensive.
* Nothing grows in the nether except for Nether Wart.
* Repairing the nether factory is the same as repairing any other factory. One diamond block will repair a nether factory to 100%. 
* If the nether factory uses tickets, then you will need two tickets for a round trip (for getting in and out of the nether) as tickets are a onetime use item.

# Making the Nether Factory
The nether factory is an end game tech and requires many expensive parts, called **aspects** for its construction. These **aspects** are produced in the aspect factory.

>**Warning:** It is possible to reinforce blocks with Aspects of Terra, which will return a normal diamond. Only have Aspects of Terra in your inventory for when you are going to build the nether factory.

Additionally, the nether factory is very expensive to produce and it is highly recommended to secure it properly within a vault to prevent it from being [stolen](https://github.com/Civcraft/FactoryMod/wiki#factory-destruction-and-permissions) by someone else.

## Making the Aspect Factory
Making the aspect factory is just like making any other factory. The materials needed for construction are in the following table and can also be found in the [factory list](https://github.com/civcraft/FactoryMod/wiki#factory-list).

|Materials Required for Construction|Amount|
|--------|------|
|[Nether Brick](http://minecraft.gamepedia.com/Nether_Brick)|1536|
|[Redstone (Dust)](http://minecraft.gamepedia.com/Redstone_%28dust%29)|1152|
|[Nether Quartz](http://minecraft.gamepedia.com/Nether_Quartz)|576|

The aspect factory Produces three types of aspects (Terra, End, and Nether). The default cost for making a nether factory is **8** of each aspect. See [cost scaling.](https://github.com/Civcraft/FactoryMod/wiki/Nether-Factory#cost-scaling-formula)

|Recipe|Materials Required|Charcoal Needed|
|----|---|---|
|1 Aspect of Terra|24 Emerald Block, 24 Diamond Blocks, 8 Gold Ore, 8 Slime Ball, and 8 Anvil|32 Charcoal|
|1 Aspect of End|256 Ender Pearl, 256 Ender Chests, and 1024 End Stone|26 Charcoal|
|1 Aspect of Nether|16 Ghast Tears, 512 Nether Quartz Ore, and 512 Glowstone|26 Charcoal|

### Total Cost for Making 8 of each Aspect

The total default cost of making 8 of each type of Aspect (Terra, End, and Nether) is as follows:

|Material|Total amount of Item Needed for 8 Aspects|# of Stacks (Provided for Convenience)|
|----------------|---------------------------------|--------------------------------------|
|Emerald Block   |192                              |3 stacks                              |
|Ender Chest     |2048                             |32 stacks                             |
|Diamond Block   |192                              |3 stacks                              |
|Glowstone       |4096                             |64 stacks                             |
|Ender Pearl     |2048                             |128 stacks                            |
|Gold Ore        |64                               |1 stack                               |
|Netherquartz Ore|4096                             |64 stacks                             |
|Endstone        |8192                             |128 stacks                            |
|Slimeball       |64                               |1 stack                               |
|Ghast Tear      |128                              |2 stacks                              |
|Iron Block      |256                              |4 stacks                              |

## Cost Scaling Formula
cost(distance) = e^1/distance - e + 1 Assuming distance is equal to or less than 5000 blocks.

## Building the Nether Factory
1. Put 8 of each Aspect in a factory.
1. Within 64 blocks vertically from the crafting table, place an obsidian block with a block of coal either directly over or below it. You don't need the coal once the factory is completed. 
1. With a stick, hit the crafting table to create the factory. Hit the crafting table again to change to the **teleport** recipe, which is free and runs indefinitely.
1. Hit the obsidian with a stick while standing on it and you will be teleported to the nether.

# Controlling Nether Factory Access
Nether factory access can be restricted to members of a citadel group, require tickets (One time use) and/or passes (Unlimited use), or made accessible to everyone.

## Limited Access
Reinforcing the nether factory crafting table with `/ctr group group-name` will limit use of the teleportation pad to members of the citadel group. For more information on Citadel see [Citadel: Group Reinforcement](https://github.com/Civcraft/Citadel/wiki#group-reinforcement) and [Citadel: Group Ranks and Adding People to Groups](https://github.com/Civcraft/Citadel/wiki#group-ranks). 

>**Note:** You can use tickets and passes in addition to this, so you can sell access to your nether factory.

## Tickets and Passes
Tickets are one time use items that are consumed when clicking the teleportation pad with it, meaning that two tickets are required for a trip into and subsequently out of the nether. Passes are unlimited use unless the owner of the nether factory changes it.

Tickets and passes are both [security notes](https://github.com/Civcraft/FactoryMod/wiki/Printing-Press#security-notes) which can be produced with the [printing press](https://github.com/Civcraft/FactoryMod/wiki/Printing-Press). 


**Setting up Tickets:**
Place a quantity of two (2) or more of these securities notes into the factory chest, the Nether Factory becomes set for one-time use. Which means that a player holding such a note in hand and left-clicking the teleport block with it will teleport and the note will immediately disappear from the player's inventory (or its count decrease by one if several of them are present) after teleporting occurs.

**Setting up Passes:**
Put a single type of security note into the factory chest. Any security notes of that type will work as unlimited use passes.

>**Note:** By putting two of one type of security note in the factory chest and one of an another type of security note will allow both tickets and passes, so you could sell tickets for one price and passes for a more significant amount.

## Public Access
To make the nether factory accessible to anyone use `/ctpublic` on the nether factory crafting table.