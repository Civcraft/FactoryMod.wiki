**Screenshots reflect old costs. Additional material costs have since been added. The costs are described in the text.**

Those helping to test please see [Test cases](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press-Test-Cases)

1.  [Purpose](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#purpose)
1.  [Important Notes](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#important-notes)
1.  [Construction](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#construction)
1.  [Recipes](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#recipes)
1.  [Setting Plates](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#setting-plates)
1.  [Printing](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#printing)
    * [Pamphlets](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#pamphlets)
    * [Books](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#books)
    * [Security notes](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#security-notes)
1.  [Calculating Efficiency](https://github.com/gmlaxfanatic/FactoryMod/wiki/Printing-Press#calculating-efficiency)

## Purpose

The printing press is used for duplicating books and printing pamphlets and watermarked notes.

## Important Notes

Be aware when constructing/using the press:

* The press starts taking inputs immediately when turned on, and can run continuously if fed enough materials.
* The press takes time for pages to pass through. At full tick rate, it takes 2 minutes for the first printed results to emerge. At 10 tps (during high server load) it would take 4 minutes.
* Shutting off the press or running out of fuel will destroy any materials inside it at the time. This is deliberate.
* The press is primarily for bulk printing. It only loads paper in multiples of 16 and ink in multiples of 2.
* If the chest fills up, any emerging results will be destroyed. This is the case is all factories, but continuous production makes it a real risk when printing books, which don't stack.

## Construction

The printing press in set out and constructed in exactly the same way as the production factories.

![Factory setup](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.32.22.png)

The default cost is 60 iron blocks, 4 stacks redstone dust, 1 stack quartz, 20 pistons, 20 gold pressure plates. These should be placed in the chest.

![50 iron blocks](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.32.29.png)

Hit the central block with a stick:

![Press created!](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.32.34.png)

## Recipes

To do anything, the press needs to be fuelled with charcoal in the furnace.

![Charcoal fuel in the furnace](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.32.41.png)

Instead of configurable recipes, the printing press has a series of modes fixed in the code. The costs are configurable, but the tasks themselves produce different outputs depending on what you feed in. Hit the central block with a stick to cycle through the modes.

## Setting plates

The first step to printing anything is to create a set of plates. These allow you to then mass-produce the book you have plates for.

To begin, put your source book in the chest. You can use a signed book, or can use an unsigned book & quill if you want the printed books to have no author.

![Source book and cost](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.33.53.png)

You will also need to add the cost of setting the plates. In the default config this is 20 iron ingots and 5 gold nuggets. The screenshot only shows the iron - gold was added later.

![Cost to set plates](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.33.54.png)

Choose the "Set plates" mode by hitting the central block with a stick.

![Choose "Set plates"](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.34.01.png)

Hitting the chest with a stick will tell you the cost if unsure. The cost is per-page - a long book will be much more expensive to create plates for. You run the factory to create the plates by hitting the furnace with a stick.

Plates appear as a book, but the lore will contain "Print plates #XXXX", where XXXX is a random number. Plates must be put in the press before you can print. Once made, you can use the plates to print.

![Plates](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.34.26.png)

## Printing

There are three print modes - books, pamphlets and security notes. To print anything, you need to put a single set of plates in the press for what you want to print.

Unlike the production factories, the printing press doesn't have a fixed lot size. It takes inputs continuously, and after a delay produces the outputs.

It will try to take paper (in lots of 4) and other materials (in proportion to paper) every few seconds. These enter the production line, and after a period of time the results will begin to emerge. This continuous production line is most fuel efficient when run for a long period of time.

The press will shut itself off when it runs out of materials and no pages are still making their way through it. If turned off early, any materials already taken are lost. To stop it and avoid wasting materials, take the paper out of the chest and wait for pages already in the press to emerge.

Above all, do not remove or change the plates while running. The press will shut off, and all half-finished pages in the machine will be lost.

### Pamphlets

The pamphlets are the cheapest thing to print, by default only taking 8 paper and 1 ink per 32 pamphlets. They are sheets of paper with the title and a snippet of content from the first page of a book. Their content is very limited (140 characters), but they can be cheaply produced in bulk.

![Materials for pamphlets](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.35.11.png)

![Switch mode to "print pamphlets"](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.35.15.png)

Materials drain away:

![Draining materials](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.35.23.png)

After a couple of minutes, the pamphlets emerge:

![Pamphlets emerge](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.35.37.png)

### Books

Books will be duplicates of the original, with a default cost of 4 paper + 1 ink sacks per 32 pages and 1 leather per book (binding). Books retain the original title, author and content of the source book.

![Materials for books](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.36.20.png)

![Change mode to print books](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.36.25.png)

Be extremely careful to take the books as they emerge as they don't stack. If the chest fills up, any books that would be produced after that will be lost!

![Book overload](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.36.46.png)

### Security notes

Security notes are similar to pamphlets but with anti-duplication features. For this they take more materials - 16 paper, 2 ink, 1 gold nugget and 6 cactus green per 64 (stack).

![Materials for security notes](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.37.42.png)

![Switch mode to print security notes](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.37.54.png)

![Output](http://mcfiles.e4u1.net/fmprintingpress/screenshots/2013-06-07_16.38.18.png)

These have a watermark on them, shown by the name and number in the lore. Since plate numbers cannot be chosen, but are randomly selected, they are very hard to forge. Even the original author needs the original plates to produce copies of a note. To get the same watermark number will take an average of 9,000 attempts, and the source book also has to be identical and have the same author.

These could be used for tickets, currency, bearer bonds, or any other application where copy-resistance is important. If the original plates are destroyed, you can be pretty sure there will never be more identical security notes created.

## Calculating efficiency

In the default configuration the press burns 12 fuel before the first results start emerging, taking 2 minutes to do so. This adds a constant extra fuel cost of 12 to each run, so large runs will be more fuel and time efficient than short ones.

For books, if P is the number of stacks of paper the press uses in a run, it will take 16P + 12 fuel. Efficiency is 16P / (16P + 12). A run of one stack will print at 57% fuel efficiency, a run of 3 stacks is 80% efficient and a double chest of paper fed in (52) is 98.6% of the maximum possible time and fuel efficiency.

Pamphlets and security notes process double the paper per tick. Efficiency is 8P / (8P + 12). A run of one stack will print at 40% fuel efficiency, a run of 3 stacks is 67% efficient and a double chest of paper fed in (52) is 97.2% of the maximum possible time and fuel efficiency.