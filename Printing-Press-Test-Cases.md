## Factory layout

     Given that we have a furnace
       And we have a workbench
       And we have a chest
      When we place the furnace, workbench and chest in a line (in that order)
       Now we have a printing press layout

## Setting up press

     Given that we have a printing press layout
       And we have 50 iron blocks
       And we have a stick
      When we place the 50 iron blocks in the chest
       And we hit the workbench with the stick
      Then we receive the message "Successfully created printing press"
       Now we have a printing press
       And it is in repair mode

## Changing modes

Change to set plates

     Given that we have a printing press
       And it is in repair mode
       And we have a stick
      When we hit the workbench with the stick
      Then we receive the message "Set mode to: Set plates"
       Now it is in set plates mode

Change to print books

     Given that we have a printing press
       And it is in set plates mode
       And we have a stick
      When we hit the workbench with the stick
      Then we receive the message "Set mode to: Print books"
       Now it is in print books mode

Change to print pamphlets

     Given that we have a printing press
       And it is in print books mode
       And we have a stick
      When we hit the workbench with the stick
      Then we receive the message "Set mode to: Print pamphlets"
       Now it is in print pamphlets mode

Change to print security notes

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have a stick
      When we hit the workbench with the stick
      Then we receive the message "Set mode to: Print security notes"
       Now it is in print security notes mode

Change back to repair

     Given that we have a printing press
       And it is in print security notes mode
       And we have a stick
      When we hit the workbench with the stick
      Then we receive the message "Set mode to: Repair"
       Now it is in repair mode

## Setting plates

Writing single-page book:

     Given that we have a book and quill
      When we write one page in the book
       And sign it
      Then we have a signed book
       And the author contains our username
       Now we have a single-page signed book

Set single page plates:

     Given that we have a printing press
       And it is in set plates mode
       And we have a single-page signed book
       And we have two charcoal
       And we have four iron ingots
       And we have one gold nugget
      When we put the charcoal in the furnace
       And we put the signed book in the chest
       And we put the iron ingots and gold nugget in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the signed book, and a signed plate with the same content
       And the signed plate will have our username as the author
       Now we have a single-page plate
      

Setting a plate without an author:

     Given that we have a printing press
       And it is in set plates mode
       And we have a book and quill
       And we have two charcoal
       And we have four iron ingots
       And we have one gold nugget
      When we write one page in the book
       And we put the charcoal in the furnace
       And we put the book and quill in the chest
       And we put the iron ingots and gold nugget in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the book and quill, and a signed plate with the same content
       And the signed plate will have a blank title
       And the signed plate will have a blank author

This isn't an ideal case - need to see if we can set the title on a plate without an author. Not worth holding back for as we can add in future, just to support anonymous authoring.

Multi-page book:

     Given that we have a book and quill
      When we write three pages in the book
       And sign it
      Then we have a signed book
       And the author contains our username
       Now we have a three-page signed book

Setting a multi-page plate:

     Given that we have a printing press
       And it is in set plates mode
       And we have a three-page signed book
       And we have six charcoal
       And we have twelve iron ingots
       And we have three gold nuggets
      When we put the charcoal in the furnace
       And we put the signed book in the chest
       And we put the iron ingots and gold nuggets in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the signed book, and a signed plate with the same three pages
       And the signed plate will have our username as the author
       Now we have a three-page plate

Short on iron ingots:

     Given that we have a printing press
       And it is in set plates mode
       And we have a three-page signed book
       And we have six charcoal
       And we have ten iron ingots
       And we have three gold nuggets
      When we put the charcoal in the furnace
       And we put the signed book in the chest
       And we put the iron ingots and gold nuggets in the chest
       And we hit the furnace with the stick
      Then we receive a message saying that we need 2 more iron ingots
       And the furnace does not light up
       And the chest contents are unchanged
       And the furnace contents are unchanged

Short on gold nuggets:

     Given that we have a printing press
       And it is in set plates mode
       And we have a three-page signed book
       And we have six charcoal
       And we have 12 iron ingots
       And we have one gold nugget
      When we put the charcoal in the furnace
       And we put the signed book in the chest
       And we put the iron ingots and gold nuggets in the chest
       And we hit the furnace with the stick
      Then we receive a message saying that we need 2 more gold nuggets
       And the furnace does not light up
       And the chest contents are unchanged
       And the furnace contents are unchanged

Run out of fuel while setting plate:

     Given that we have a printing press
       And it is in set plates mode
       And we have a three-page signed book
       And we have four charcoal
       And we have twelve iron ingots
       And we have three gold nuggets
      When we put the charcoal in the furnace
       And we put the signed book in the chest
       And we put the iron ingots and gold nuggets in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest contents will be unchanged
       And the furnace will be empty

## Printing pamphlets

Bare minimum pamphlet run:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 13 charcoal
       And we have a single-page plate
       And we have 16 paper
       And we have 2 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 24 pamphlets
       And the pamphlets should have the title of the book as their display name
       And the pamphlets should have up to 140 characters of the book content as their lore
       And the chest will contain no paper or ink sacks
       And the furnace will be empty

Stack of paper run:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 16 charcoal
       And we have a single-page plate
       And we have 64 paper
       And we have 8 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 96 pamphlets
       And the chest will contain no paper or ink sacks
       And the furnace will be empty

Larger run:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 32 charcoal
       And we have a single-page plate
       And we have 320 (5 stacks) paper
       And we have 40 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 480 pamphlets
       And the chest will contain no paper or ink sacks
       And the furnace will be empty

Run when short on ink sacks:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 16 charcoal
       And we have a single-page plate
       And we have 64 paper
       And we have 6 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 72 pamphlets
       And the chest will contain 16 paper and no ink sacks
       And the furnace will contain 1 charcoal

Run with extra ink sacks:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 16 charcoal
       And we have a single-page plate
       And we have 64 paper
       And we have 10 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 96 pamphlets
       And the chest will contain no paper and two ink sacks
       And the furnace will be empty

Run short of fuel:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 15 charcoal
       And we have a single-page plate
       And we have 320 (5 stacks) paper
       And we have 40 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 72 pamphlets
       And the chest will contain 80 paper and 10 ink sacks
       And the furnace will be empty

In this case we're cut off mid-run. Pamphlets have started emerging and not all inputs have been consumed when we run out but all of those in the pipeline are lost.

Deliberately stop press:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 32 charcoal
       And we have a single-page plate
       And we have 320 (5 stacks) paper
       And we have 40 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we watch the furnace
       And wait until there is exactly 17 charcoal left
       And we hit the furnace with the stick to interrupt it
      Then the chest will contain the plate
       And the chest will contain 72 pamphlets
       And the chest will contain 80 paper and 10 ink sacks
       And the furnace will contain 17 charcoal

This has the same effect as the fuel running out - all pamphlets in the pipeline are lost.

Three-page plate as pamphlet source uses only first page:

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 13 charcoal
       And we have a three-page plate
       And we have 16 paper
       And we have 2 ink sacks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 24 pamphlets
       And the pamphlets should have the title of the book as their display name
       And the pamphlets should have up to 140 characters of the first page of the book content as their lore
       And the chest will contain no paper or ink sacks
       And the furnace will be empty


## Printing books

Bare minimum single-page book run:

     Given that we have a printing press
       And it is in print books mode
       And we have 13 charcoal
       And we have a single-page plate
       And we have 16 paper
       And we have 2 ink sacks
       And we have 16 leather
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks and leather in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 16 books
       And the books should have the same title, author and content as the original
       And the chest will contain no paper, ink sacks or leather
       And the furnace will be empty

Bare minimum three-page book run:

     Given that we have a printing press
       And it is in print books mode
       And we have 13 charcoal
       And we have a three-page plate
       And we have 16 paper
       And we have 2 ink sacks
       And we have 5 leather
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks and leather in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 5 books
       And the books should have the same title, author and content as the original
       And the chest will contain no paper, ink sacks or leather
       And the furnace will be empty

**Test failed - will actually require 6 leather since it rounds up. Will change this to round down to the number of complete books' worth of paper loaded. This will avoid loss of a binding when total pages not divisible by 16.**

Stack of paper three-page book run:

     Given that we have a printing press
       And it is in print books mode
       And we have 16 charcoal
       And we have a three-page plate
       And we have 64 paper
       And we have 10 ink sacks
       And we have 21 leather
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks and leather in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 21 books
       And the books should have the same title, author and content as the original
       And the chest will contain no paper, ink sacks or leather
       And the furnace will be empty

Big three-page book run:

     Given that we have a printing press
       And it is in print books mode
       And we have 32 charcoal
       And we have a three-page plate
       And we have 320 (5 stacks) paper
       And we have 40 ink sacks
       And we have 106 leather
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks and leather in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we continuously collect any books that emerge, storing them
       And we wait until it turns off
      Then the chest will contain the plate
       And we will have 106 books
       And the books should have the same title, author and content as the original
       And the chest will contain no paper, ink sacks or leather
       And the furnace will be empty

Note - counting this requires the operator to continuously remove books as too many would be printed to fit in even a double chest

Limited by bindings:

     Given that we have a printing press
       And it is in print books mode
       And we have 32 charcoal
       And we have a three-page plate
       And we have 320 (5 stacks) paper
       And we have 40 ink sacks
       And we have 20 leather
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks and leather in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
       And we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 20 books
       And the books should have the same title, author and content as the original
       And the chest will contain 4 stacks of paper and 32 ink sacks
       And the chest will contain no leather
       And the furnace will contain 16 charcoal

## Printing security notes

Bare minimum security note run:

     Given that we have a printing press
       And it is in print security notes mode
       And we have 13 charcoal
       And we have a single-page plate
       And we have 16 paper
       And we have 2 ink sacks
       And we have 6 cactus green
       And we have 1 gold nugget
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks, cactus green and gold nugget in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 24 security notes
       And the security notes should have the title of the book as their display name
       And the security notes should have up to 140 characters of the book content as their lore
       And the chest will contain no paper, ink sacks, cactus green or gold nuggets
       And the furnace will be empty

Stack of paper security note run:

     Given that we have a printing press
       And it is in print security notes mode
       And we have 16 charcoal
       And we have a single-page plate
       And we have 64 paper
       And we have 8 ink sacks
       And we have 24 cactus green
       And we have 4 gold nuggets
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks, cactus green and gold nuggets in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 96 security notes
       And the chest will contain no paper, ink sacks, cactus green or gold nuggets
       And the furnace will be empty

Larger security note run:

     Given that we have a printing press
       And it is in print security notes mode
       And we have 16 charcoal
       And we have a single-page plate
       And we have 320 (5 stacks) paper
       And we have 40 ink sacks
       And we have 120 cactus green
       And we have 20 gold nuggets
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks, cactus green and gold nuggets in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 480 security notes
       And the chest will contain no paper, ink sacks, cactus green or gold nuggets
       And the furnace will be empty

Limited by cactus green:

     Given that we have a printing press
       And it is in print security notes mode
       And we have 16 charcoal
       And we have a single-page plate
       And we have 64 paper
       And we have 8 ink sacks
       And we have 17 cactus green
       And we have 4 gold nuggets
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks, cactus green and gold nuggets in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 48 security notes
       And the chest will contain 32 paper, 4 ink sacks, 5 cactus green and 2 gold nuggets
       And the furnace will contain 2 charcoal

Limited by gold nuggets:

     Given that we have a printing press
       And it is in print security notes mode
       And we have 16 charcoal
       And we have a single-page plate
       And we have 64 paper
       And we have 8 ink sacks
       And we have 24 cactus green
       And we have 2 gold nuggets
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper, ink sacks, cactus green and gold nuggets in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 48 security notes
       And the chest will contain 32 paper, 4 ink sacks, 12 cactus green and no gold nuggets
       And the furnace will contain 2 charcoal


## Repair

Getting in to disrepair:

     Given that we have a printing press
      When I break the workbench
       And then replace it
       And I hit the chest with the stick
      Then I receive the message "Printing press: Off with 0% health."
       Now I have a broken printing press

Partial repair:

     Given that we have a broken printing press
       And it is in repair mode
       And we have 2 charcoal
       And we have 3 iron blocks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the iron blocks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
       And we hit the chest with the stick
      Then we receive the message "Printing press: Off with 60% health."
       And the chest will contain nothing
       And the furnace will contain 1 charcoal

Full repair:

     Given that we have a broken printing press
       And it is in repair mode
       And we have 2 charcoal
       And we have 5 iron blocks
       And we have a stick
      When we put the charcoal in the furnace
       And we put the iron blocks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
       And we hit the chest with the stick
      Then we receive the message "Printing press: Off with 100% health."
       And the chest will contain nothing
       And the furnace will contain 1 charcoal