# General Module Information  

* Most modules work in the same way.
  * You say the keyword of the module (usually just the name of the module).
  * The bot will listen for certain terms (based on the module) to take as the parameters of the module.
  * The bot will repeat the parameters it heard so that you can verify it's right. Right after, it will say the correct action to take.
  * The boy will let you know if there was any error. In that case, simply repeat the same command.

* There are two types of modules currently supported. More info about specific types are below.
  * [Single Step Modules](https://github.com/Multipixels/Keep-Talking-and-Nobody-Explodes-Bot/wiki/Vanilla-Modules-Instruction-Guides#single-step-modules)
  * [Multi Step Modules](https://github.com/Multipixels/Keep-Talking-and-Nobody-Explodes-Bot/wiki/Vanilla-Modules-Instruction-Guides#multi-step-modules)

* Most modules have prerequisite widgets, such as the number of current strikes and labels.
  * Some modules will warn you if you don't specify the widget, some will not.
  * It's suggested to initialize all widget information when you start the bomb.
  * More information about widgets is found [here].

<!----------------------------------------------------------------------------------------------------------------------------------->

# Single Step Modules  

* The following modules only require one line of speech input.  
* To make sure that the bot hears you correctly, the bot will respond back with the input parameters initially, and then the correct action to take.  
* If the bot can't understand what you said, it mishears a word, or simply didn't hear you, the bot will ask to repeat your command.

<!----------------------------------------------------------------------------------------------------------------------------------->

## Simple Wires  

**Default Keywords**
* Simple Wires
* Wires  

**Prerequisites**
* Serial Number

**Description**
* Three to six differently colored horizontal wires are shown. 
* One wire must be cut to defuse the module.

**Input**
* List the colors of the wires from top to bottom.  
  * Colors
    * Red
    * Yellow
    * Blue
    * Black
    * White

**Output**
* The bot will say which wire to cut.

**Example**

<!----------------------------------------------------------------------------------------------------------------------------------->

## Complicated Wires  

**Default Keywords**
* Complicated Wires

**Prerequisites**
* Serial Number
* Parallel Ports
* Batteries

**Description**
* Three to six differently colored vertical wires are shown. 
* Wires may have different symbols and different patterns as well.

**Input**
* List the color and symbol of the wires from left to right, saying "next" after each wire. The pattern does not matter.  
  * Colors
    * White
    * Red
    * Blue
    * Both (also Purple)
      * If you say Red when you've already said Blue, or vice-versa, it'll interpret it as both.
  * Symbols
    * Star
    * LED (also Light, Lit, One, or On)

**Output**
* The bot will repeat back which wires to cut.

**Example**

<!----------------------------------------------------------------------------------------------------------------------------------->

## Button  

**Default Keywords**
* Simple Button
* Button 

**Prerequisites**
* Batteries
* Labels

**Description**
* There's a colored button with a phrase or word. When held, there's a colored light.
* Although the button has two steps, both steps are independent of each other. The step you're solving must be specified in the input.

**Input**
* First Step
  * Say the color of the button, as well as the text on it.
* Second Step
  * If the first step results in holding the button, the light will show a color.
  * Say "light" and the color of the light.

**Output**
* The bot will repeat back which wire to cut.

**Example**

<!----------------------------------------------------------------------------------------------------------------------------------->

## Keypad  

<!----------------------------------------------------------------------------------------------------------------------------------->

## Maze   

<!----------------------------------------------------------------------------------------------------------------------------------->

## Morse Code  

<!----------------------------------------------------------------------------------------------------------------------------------->

## Password  

<!----------------------------------------------------------------------------------------------------------------------------------->

## Simon Says  

<!----------------------------------------------------------------------------------------------------------------------------------->

## Who's On First?

<!----------------------------------------------------------------------------------------------------------------------------------->

# Multi Step Modules  

* The following modules require multiple steps to fully complete.  
  * The bot will repeat back the input parameters. If they're incorrect, repeat the command again and it'll overwrite the previous input.  
  * If the bot repeats back the correct input (it doesn't mishear you), do the action it tells you to do.  
* To proceed to the next step of the module, start your next command with "**Next**" to let the bot know that you've proceeded to the next step.  
* In order to fully reset the module, say the module keyword and "**Reset**". It'll start back to stage 1 of that module for the next time you use it.  
* **Extra care needs to be taken with multi step modules**. The bot will take no liability if you forget to say "Next" and it overwrites the previous input.  

<!----------------------------------------------------------------------------------------------------------------------------------->

## Sequence Wires  

**Default Keywords**: Sequence Wires, Wire Sequence, Sequence  
**Prerequisites**: None.

**Input**:  

**Output**: The bot will repeat back the colors of each wire, then which wires to cut.

**Example**

<!----------------------------------------------------------------------------------------------------------------------------------->

## Memory 

<!----------------------------------------------------------------------------------------------------------------------------------->