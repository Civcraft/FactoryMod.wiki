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

## Printing pamphlets
