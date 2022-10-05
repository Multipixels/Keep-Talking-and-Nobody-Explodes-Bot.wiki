# Single Step Modules  

* The following modules only require one line of speech input.  
* To make sure that the bot hears you correctly, the bot will respond back with the input parameters initially, and then the correct action to take.  
* If the bot can't understand what you said, it mishears a word, or simply didn't hear you, the bot will ask to repeat your command.

## Simple Wires  

**Default Keywords**: Simple Wires, Wires  
**Prerequisites**: Serial Number

**Input**: Simply list the colors of the wires from left to right.  
**Output**: The bot will repeat back the colors of the wires, then which wire to cut.

**Example**

## Complicated Wires  

**Default Keywords**: Simple Wires, Wires  
**Prerequisites**: Serial Number

**Input**: Simply list the color of the wires from left to right.  
**Output**: The bot will repeat back which wire it'll cut.

**Example**

## Button  
## Keypad  
## Maze   
## Morse Code  
## Password  
## Simon Says  
## Who's On First?

# Multi Step Modules  

* The following modules require multiple steps to fully complete.  
  * The bot will repeat back the input parameters. If they're incorrect, repeat the command again and it'll overwrite the previous input.  
  * If the bot repeats back the correct input (it doesn't mishear you), do the action it tells you to do.  
* To proceed to the next step of the module, start your next command with "**Next**" to let the bot know that you've proceeded to the next step.  
* In order to fully reset the module, say the module keyword and "**Reset**". It'll start back to stage 1 of that module for the next time you use it.  
* **Extra care needs to be taken with multi step modules**. The bot will take no liability if you forget to say "Next" and it overwrites the previous input.  
* Proceed with caution. 

## Sequence Wires  

**Default Keywords**: Sequence Wires, Wire Sequence, Sequence  
**Prerequisites**: None.

**Input**:  

**Output**: The bot will repeat back the colors of each wire, then which wires to cut.

**Example**

## Memory 