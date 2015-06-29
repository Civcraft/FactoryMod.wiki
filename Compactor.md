## Description

A **General Compactor/Decompactor** is a new type of factory, and is based on the [FactoryMod](https://github.com/Civcraft/FactoryMod) server plugin. It is subject to the same general general rules of usage and limitations, such as not being able to be physically moved after being set up, and requiring monthly repairs to remain active.

*(It is the full featured replacement for the temporary Emerald Cauldron-specific 'Nether Compactor', whose sole purpose was to produce crates for XP. The Nether Compactor is no longer available, and only the General Compactor may be used.)*

## Purpose

Trade at volume currently requires unreliable and in some cases dangerous or lossy solutions such as supercarts (see: cobblestone explosion spread across Orion and Olympia). A general purpose compactor will allow people to transport large amounts of goods in their inventory without the only recourse being exploiting unstable or broken game mechanics. 

## Important Notes

**Compacted items _can_ be placed, but lore is not preserved. When you break the item to get it back, it will no longer be considered compacted, at a loss of all but one in the stack.** 

**tl;dr Don't place or use or eat compacted items, you will be sad if you do.**

Only full stacks of materials can be compacted.

Only items without lore can be compacted (you can't compact compacted items!).

Once started, compaction will continue until fuel, crates, or full stacks of items run out.

Once started, decompaction will continue until fuel or compacted items run out. *It will currently not stop running simply because it is full* so leaving decompaction unattended *will* cause you to lose items.

Many items are intentionally not compactable. Books, Banners, Fireworks, Beacons, and the like cannot be compacted due to easy duplication bugs.

## Construction Costs

To create a compactor, put the following in the Factory's chest:

* 64 "Crates"
* 16 Redstone Blocks
* 128 Pistons
* 64 Iron Ingots
* 48 Slimeballs

and hit the crafting table with a stick. These items are to "emulate" constructing a physical, reinforced compactor with a ready supply of crate mechanisms. 

To fully repair, it costs 6 "Crates", 12 Redstone Dust, 12 Pistons, 6 Iron Ingots, and 6 Slimeballs, with 12 Charcoal as fuel. 

To build "Crate" objects (lored chests), use the Carpentry factory, which has a new "Craft Compactor Crate" recipe. The recipe costs:

* 27 Chests
* 4 Iron Ingots
* 256 Fences

and produces 54 Lored "Crate" Chests. The lore will read "A crate for compacting items".

## Execution Costs and Outcomes

### Compacting
Put Crate objects in the chest. Then, full stacks of items can be compacted, one stack at a time. Compacting each stack consumes a single Crate and a single charcoal. Once the compaction process is started, it will continue until all stacks, or crates, or fuel is consumed, whichever runs out first.

### Decompacting
Put compacted items in the chest. Single compacted items become a full stack of the same item; be sure sufficient room is available in the chest or the items will be lost. Decompaction will continue until all single compacted items are decompacted into full items, regardless of if there is room in the chest or not, or until fuel runs out.