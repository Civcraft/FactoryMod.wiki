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

     Given that we have a printing press
       And it is in set plates mode
       And we have a book and quill
       And we have two charcoal
       And we have four iron ingots
       And we have one gold nugget
      When we write one page in the book
       And sign it
      Then we have a single-page signed book
       And the author contains our username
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

Setting a multi-page plate:

     Given that we have a printing press
       And it is in set plates mode
       And we have a book and quill
       And we have six charcoal
       And we have twelve iron ingots
       And we have three gold nuggets
      When we write three pages in the book
       And sign it
      Then we have a three-page signed book
       And the author contains our username
      When we put the charcoal in the furnace
       And we put the signed book in the chest
       And we put the iron ingots and gold nuggets in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the signed book, and a signed plate with the same three pages
       And the signed plate will have our username as the author
       Now we have a three-page plate

## Printing pamphlets

Bare minimum pamphlet run

     Given that we have a printing press
       And it is in print pamphlets mode
       And we have 12 charcoal
       And we have a single-page plate
       And we have 16 paper
       And we have 2 ink sack
       And we have a stick
      When we put the charcoal in the furnace
       And we put the plate, paper and ink sacks in the chest
       And we hit the furnace with the stick
      Then the furnace lights up
      When we wait until it turns off
      Then the chest will contain the plate
       And the chest will contain 24 pamphlets
       And the chest will contain no paper or ink sacks
       And the furnace will be empty