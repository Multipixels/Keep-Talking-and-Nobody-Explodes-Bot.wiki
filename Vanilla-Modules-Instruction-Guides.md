# General Module Information  

* Most modules work in the same way.
  * You say the keyword of the module (usually just the name of the module).
  * The bot will listen for certain terms (based on the module) to take as the parameters of the module.
  * The bot will repeat the parameters it heard so that you can verify whether they're right. Right after, it will say the correct action to take.
  * The bot will let you know if there was any error. In that case, simply repeat the same command.

* There are two types of modules currently supported. More info about specific types are below.
  * [Single Step Modules](https://github.com/Multipixels/Keep-Talking-and-Nobody-Explodes-Bot/wiki/Vanilla-Modules-Instruction-Guides#single-step-modules)
  * [Multi Step Modules](https://github.com/Multipixels/Keep-Talking-and-Nobody-Explodes-Bot/wiki/Vanilla-Modules-Instruction-Guides#multi-step-modules)

* Most modules have prerequisite widgets, such as the number of current strikes and labels.
  * Some modules will warn you if you don't specify the widget, some will not.
  * It's suggested to initialize all widget information when you start the bomb.
  * More information about widgets is found [here](https://github.com/Multipixels/Keep-Talking-and-Nobody-Explodes-Bot/wiki/Vanilla-Widgets-Instruction-Guides).

<!----------------------------------------------------------------------------------------------------------------------------------->

# Single Step Modules  

* The following modules only require one line of speech input.  
* To make sure that the bot hears you correctly, the bot will respond back with the input parameters initially, and then the correct action to take.  
* If the bot can't understand what you said, it mishears a word, or simply didn't hear you, the bot will ask to repeat your command.

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Simple Wires</summary>  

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
* The bot will respond back with which wire to cut.

**Example**  

<img src="https://user-images.githubusercontent.com/75509898/194429258-426d3696-eb77-43f3-ae6b-867bba8f3189.png" width="250" height="250" />  

**Input**: Wires, black white blue blue.  
**Output**: Cut the _nth_ wire.  
_Depends on prerequisite widgets._

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Complicated Wires</summary>  

## Complicated Wires  

**Default Keywords**
* Complicated Wires
* Complex Wires

**Prerequisites**
* Serial Number
* Parallel Ports
* Batteries

**Description**
* Three to six differently colored vertical wires are shown. 
* Wires may have different symbols and different patterns as well.

**Input**
* List the color and symbol of the wires from left to right, saying "next" after each wire.  
  * Colors
    * White
    * Red
    * Blue
    * Both
      * Saying both "Red" and "Blue" also counts as Both. 
      * Purple is also accepted.
  * Symbols
    * _None_
      * No need to say anything. Not specifying a symbol will default to None.
    * Star
    * LED
      * Light, Lit, One, and On are also accepted.
  * Next

**Output**
* The bot will respond back with the frequency to input.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194441225-2150596e-6459-4e09-9e9b-17c3b92b2ad0.png" width="250" height="250" />  

**Input**: Red star, next, white star LED, next, white, next, red blue LED, next, red blue LED star  
**Output**: [Cut/Don't cut] * 6  
_Depends on prerequisite widgets._

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Button</summary>  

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
* First Step
  * The bot will respond back with whether to press the button or to hold the button. 
    * If it's hold, proceed to the Second Step of input.
* Second Step
  * The bot will respond back with the number that must appear on the countdown timer before you can let go of the button.

**Example**  

**Step 1**  
<img src="https://user-images.githubusercontent.com/75509898/194441672-e05c72e2-b951-47f3-8638-fb1e2f70a94f.png" width="250" height="250" />  

**Input**: Button white abort.  
**Output**: [Press/Hold] the button.  
_Depends on prerequisite widgets._

-----

**Step 2**  
<img src="https://user-images.githubusercontent.com/75509898/194441684-661e7b4e-4671-4b16-be4a-c9ef92871ce4.png" width="250" height="250" />  

**Input**: Button light yellow.  
**Output**: Hold until there's a [number] on the timer.  
_Depends on prerequisite widgets._

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Keypad</summary>  

## Keypad  

**Default Keywords**
* Keypad

**Prerequisites**
* None

**Description**
* Four symbols are shown. They must be clicked on in a certain order.

**Input**
* List the symbols that appear on the keypad. Each symbol has keywords. In the future, you'll be able to add custom keywords to each symbol.
  * | Symbol | Input Description(s) | Symbol | Input Description(s) | Symbol | Input Description(s) | Symbol | Input Description(s) |
    | --- | --- | --- | --- | --- | --- | --- | --- |
    | <img src="https://user-images.githubusercontent.com/75509898/194925696-901c2fac-7378-471c-bacb-721b74d068c3.png" width="50" height="50" />   | "copyright" | <img src="https://user-images.githubusercontent.com/75509898/194925744-bb29f379-a428-40da-9b1d-c5b92eed92f0.png" width="50" height="50" />   | "black star", "filled star" | <img src="https://user-images.githubusercontent.com/75509898/194925790-5d27acc2-0a05-421e-9158-72ea4a4d2b52.png" width="50" height="50" />   | "white star", "hollow star" | <img src="https://user-images.githubusercontent.com/75509898/194925831-695f787b-a638-4bba-ac1d-949c75f47d5f.png" width="50" height="50" /> | "smiley", "smile" |
    | <img src="https://user-images.githubusercontent.com/75509898/194926447-b6403bef-d21c-4142-91a2-521901f7e48f.png" width="50" height="50" />   | "two k", "double k", "mirror k" | <img src="https://user-images.githubusercontent.com/75509898/194926479-15f39858-f28e-47ae-a004-ca85ee3312b9.png" width="50" height="50" />   | "omega" | <img src="https://user-images.githubusercontent.com/75509898/194926537-057b65e0-a310-4d70-93c3-4a7a442b875b.png" width="50" height="50" />   | "spider", "squid knife" | <img src="https://user-images.githubusercontent.com/75509898/194926571-e9590106-a16e-416d-b839-cbe5c050536a.png" width="50" height="50" />   | "pumpkin", "eye mustache", "eye with mustache" |
    | <img src="https://user-images.githubusercontent.com/75509898/194926801-46809608-43f9-4cde-80ef-cd8356e11397.png" width="50" height="50" />   | "cursive h", "hook n" | <img src="https://user-images.githubusercontent.com/75509898/194928458-a733c26f-772a-45aa-81ca-9624baf4698a.png" width="50" height="50" />   | "teepee" | <img src="https://user-images.githubusercontent.com/75509898/194926852-7b39cf64-5e30-4702-bdbd-89d6e6821d9a.png" width="50" height="50" />   | "six" | <img src="https://user-images.githubusercontent.com/75509898/194926874-db0faaed-5439-4540-809c-ad196659c199.png" width="50" height="50" />   | "squiggly n" |
    | <img src="https://user-images.githubusercontent.com/75509898/194926911-fc412467-ffd2-43ba-b01b-af0de8dddb61.png" width="50" height="50" />   | "at", "a t" | <img src="https://user-images.githubusercontent.com/75509898/194927723-5b95fd2a-df91-498f-ad19-adbbd51bcf15.png" width="50" height="50" />   | "a e" | <img src="https://user-images.githubusercontent.com/75509898/194927916-ac1d5de4-4082-43ef-81a1-3721478169f0.png" width="50" height="50" />   | "melted three" | <img src="https://user-images.githubusercontent.com/75509898/194927954-063e73ad-b7da-4bce-af8c-a642b8b5a628.png" width="50" height="50" />   | "euro" |
    | <img src="https://user-images.githubusercontent.com/75509898/194928845-cfff255a-2593-4070-903b-fb4c86b7fc1a.png" width="50" height="50" />   | "circle" | <img src="https://user-images.githubusercontent.com/75509898/194928037-57a3d6a3-41cd-4497-be73-45888fb43adc.png" width="50" height="50" />   | "n with hat", "backwards n" | <img src="https://user-images.githubusercontent.com/75509898/194928907-f11aa32e-8706-4ff7-88d4-95c85a5d355b.png" width="50" height="50" />   | "dragon", "three with tail", "alien three" | <img src="https://user-images.githubusercontent.com/75509898/194928949-c2c49f66-0769-47fb-95aa-641397ff46af.png" width="50" height="50" />   | "question mark" |
    | <img src="https://user-images.githubusercontent.com/75509898/194929014-4ff66a51-2f4f-4bf9-854c-4a89b0eb811e.png" width="50" height="50" />   | "paragraph" | <img src="https://user-images.githubusercontent.com/75509898/194929047-241c7b5e-7a6b-44f0-9ff9-69eb6fd57f8f.png" width="50" height="50" />   | "right c", "forward c", "regular c" | <img src="https://user-images.githubusercontent.com/75509898/194929089-5d5d4e88-6c67-466d-a650-0dfac7d84e78.png" width="50" height="50" />   | "backward c", "left c" | <img src="https://user-images.githubusercontent.com/75509898/194929127-95a8e24b-b405-41c8-9530-76f3d9297197.png" width="50" height="50" />   | "pitchfork", "trident" |
    | <img src="https://user-images.githubusercontent.com/75509898/194929188-7b182856-7290-4c2e-a085-515ab1118082.png" width="50" height="50" />   | "tripod" | <img src="https://user-images.githubusercontent.com/75509898/194929225-a2da4cca-f6d0-4a21-aab3-62dd3d427caf.png" width="50" height="50" />   | "cursive", "loop" | <img src="https://user-images.githubusercontent.com/75509898/194929324-80f6f9cf-5aae-42ce-bb6d-cc724fdfd562.png" width="50" height="50" />   | "puzzle", "tracks" | <img src="https://user-images.githubusercontent.com/75509898/194929354-d38c8004-729b-4e9d-a1a2-d6fac1a1cb02.png" width="50" height="50" />   | "balloon", "o with tail" |
    | <img src="https://user-images.githubusercontent.com/75509898/194929392-3992c96b-d40b-40c5-8297-bd2825ac2e44.png" width="50" height="50" />   | "weird nose" | <img src="https://user-images.githubusercontent.com/75509898/194929434-497ce6e9-1521-417f-aeaf-5c6dffcf9caa.png" width="50" height="50" />   | "weird a", "upside downey" | <img src="https://user-images.githubusercontent.com/75509898/194929473-fc557a8f-44ff-426d-bdef-af8a347c0a8f.png" width="50" height="50" />   | "t b", "b t", "b inside t", "t inside b" |

**Output**
* The bot will respond back with the order to press the buttons in.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194931595-80e9e50b-0586-46d4-b402-5e622f005d0a.png" width="250" height="250" />  

**Input**: Keypad smiley, mirror k, question mark, six.  
**Output**: The order is: six, mirror k, question mark, smiley.

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Maze</summary>  

## Maze   

**Default Keywords**
* Maze

**Prerequisites**
* None

**Description**
* A 6x6 grid is shown. It has two green circles, one white light, and a red triangle.
* There are invisible walls that only the bot can see. The bot will tell you the directions to take to solve the maze.
  * The green circles are used as a reference for which maze you're on.
  * The red triangle is your target.
  * The white light is your current position.

**Input**
* The bot uses a coordinate system for positions. More options will be made to change this in the future.
  * Top left is (1, 1). Top right is (6, 1). Bottom left is (1, 6). Bottom right is (6, 6).
* Input the coordinates of the two references, then the target, and then finally the player.
  * The second circle is unnecessary. Mentioning only one of the two circles and then proceeding works as well.

**Output**
* The bot will respond back with the directions.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194772166-05ba0d46-4dc9-483d-95d4-0faf52a9cc8c.png" width="250" height="250" />  

**Input**: Maze (4, 1) _(3, 4)*_ (5, 4) (6, 1)  
_Second coordinates not necessary, but can be included_    
**Output**: Down, Down, Down, Left

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Morse Code</summary>  

## Morse Code  

**Default Keywords**
* Morse
* Binary

**Prerequisites**
* None

**Description**
* A flashing light is shown, alongside a radio with a frequency.
* The flashing light represents Morse code. A short flash is a dot, a long flash is a dash, a long pause is a gap between letters, and a super long pause is a reset.
* This module may be more difficult to input for some, so it's **recommended** to use a paper and pen to record down the pattern before inputting it.
* Deciphered words will map to frequencies to put into the module.

**Input**
* Although all words consist of five letters, only the first three will be required to solve the module.
* After the reset, input the short and long flashes, saying "Next" after each letter.
  * Short
    * Dot and Zero will also be accepted.
  * Long
    * Dash and One will also be accepted.
  * Next

**Output**
* The bot will respond back with the frequency input.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194783098-c8133235-e879-4311-b504-0c5344de763b.png" width="250" height="250" />  
_Morse code is flashing \_... .\_. .. \_.\_. \_.\__

**Input**: Morse code, long short short short, next, short long short, next, short short  
**Output**: 3.575  

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Password</summary>  

## Password 

**Default Keywords**
* Password

**Prerequisites**
* None

**Description**
* Five letters are shown. Each letter has six different options.
* There will be a five letter word password to input.
  * There is only one unique password possible.

**Input**
* Input all letter possibilities in each slot.
  * There is no need to do all five slots. Typically, the first three to four narrows it down well enough.
* Say "_Next_" after each slot.

**Output**
* The bot will respond back with the different password possibilities.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194773050-eb13e65e-2ab9-4273-9783-68b8c5f90b89.png" width="250" height="250" />  

**Input**: Password (W, E, M, I, N, O) Next (S, H, Q, A, V, Y) Next (J, P, E, H, Q, D)  
**Output**: Try: Every, Their, There, These, Where

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Simon Says</summary>  

## Simon Says  

**Default Keywords**
* Simon Says
* Simon

**Prerequisites**
* Strikes
* Serial Number

**Description**
* Four colored lights are shown, one of which is blinking.
* The module is a game of Simon Says, except the flashing color represents another color.

**Input**
* Input the flashing color. You can say multiple colors at once.
  * Colors
    * Red
    * Yellow
    * Blue
    * Green

**Output**
* The bot will respond back with the color to press.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194773266-258615be-e6ac-4278-a94c-dd09c651dba1.png" width="250" height="250" />  
  * The yellow light is flashing.

**Input**: Simon Says yellow.  
**Output**: Input [color].  
_Depends on prerequisite widgets._

**Input**: Simon Says yellow blue red.  
**Output**: Input [color] [color] [color].  
_Depends on prerequisite widgets._


</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Who's On First?</summary>  

## Who's On First?

**Default Keywords**
* Who's on First

**Prerequisites**
* None

**Description**
* A word display at the top. Six buttons with different words at the bottom.
* Although Who's on First has two steps, both steps are independent of each other. The step you're solving must be specified in the input.
* There are three rounds of this module.

**Input**
* First Step
  * Say the word on the top display.  
  * <details>
      <summary>First Step Key Words</summary>

    | Word Display | Input Description(s) |
    | --- | --- |
    | " " | "literally nothing", "empty" |
    | "blank" | "blank word", "b l a n k" |
    | "c" | "c letter" |
    | "cee" | "c word with c", "c e e" |
    | "display" | "display" |
    | "first" | "first" |
    | "hold on" | "hold on" |
    | "lead" | "follow the lead", "l e a d", "pencil" |
    | "led" | "l e d", "light", "tv" |
    | "leed" | "l e e d", "leed", "l e d with two e", "lead with two e" |
    | "no" | "no" |
    | "nothing" | "nothing", "nothing word" |
    | "okay" | "okay" |
    | "read" | "read book" |
    | "red" | "red color" |
    | "reed" | "reed mouth", "read instrument", "reed rod" |
    | "says" | "says" |
    | "see" | "s e e", "see word" |
    | "their" | "their possessive" |
    | "there" | "there place" |
    | "they are" | "they are separate" |
    | "they're" | "they're conjunction" |
    | "ur" | "u r letter" |
    | "yes" | "yes" |
    | "you are" | "you are separate" |
    | "you're" | "you're conjunction" |
    | "your" | "your possessive" |
    | "you" | "you word", "you" |

    </details>

* Second Step
  * Say the word on the button in the position given by the first step.
  * Say "Second" to let the bot know to be on the second step.
  * <details>
      <summary>Second Step Key Words</summary>

    | Button Word Display | Input Description(s) |
    | --- | --- |
    | "blank" | "blank word", "b l a n k, blank" |
    | "done" | "done" |
    | "first" | "first" |
    | "hold" | "hold" |
    | "left" | "left" |
    | "like" | "like" |
    | "middle" | "middle" |
    | "next" | "next" |
    | "no" | "no" |
    | "nothing" | "nothing word" |
    | "okay" | "okay" |
    | "press" | "press" |
    | "ready" | "ready" |
    | "reed" | "reed mouth", "read instrument", "reed rod" |
    | "sure" | "sure" |
    | "u" | "you letter" |
    | "uh huh" | "two three" |
    | "uh uh" | "two two" |
    | "uhhh" | "four" |
    | "ur" | "u r letter" |
    | "wait" | "wait" |
    | "what" | "what" |
    | "what?" | "what question" |
    | "yes" | "yes" |
    | "you are" | "you are separate" |
    | "you're" | "you're conjunction" |
    | "your" | "your possessive" |
    | "you" | "you word, you" |
    </details>

**Output**
* First Step
  * The bot will respond back with the button position for the second step.
* Second Step
  * The bot will respond back with a list of buttons to press. Only press the first one that appears on the module.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194783236-a7e880e6-b036-4673-82fa-24995c1cc222.png" width="250" height="250" />  

**Step 1**  

**Input**: Who's On First, Yes  
**Output**: Middle left.

-----

**Step 2** 

**Input**: Who's On First, second, nothing word  
**Output**: Uhhh, right, okay, middle, yes, blank, no, press, left, what, wait, first, nothing  
_Press the first one that appears on the module. In this case, it'd be Uhhh_

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

# Multi Step Modules  

* The following modules require multiple steps to fully complete.  
  * The bot will repeat back the input parameters. If they're incorrect, repeat the command again and it'll overwrite the previous input.  
  * If the bot repeats back the correct input (it doesn't mishear you), do the action it tells you to do.  
* To proceed to the next step of the module, start your next command with "**Next**" to let the bot know that you've proceeded to the next step.  
* In order to fully reset the module, say the module keyword and "**Reset**". It'll start back to stage 1 of that module for the next time you use it.  
* **Extra care needs to be taken with multi step modules**. The bot will take no liability if you forget to say "Next" and it overwrites the previous input.  

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Sequence Wires</summary>  

## Sequence Wires  

**Default Keywords**
* Wire Sequence
* Sequence Wires
* Sequence

**Prerequisites**
* Nothing

**Description**
* Up to three colored wires are shown connecting a number to a letter.
* There's four stages to this module, which are all reliant on previous stages.
* Say Sequence Reset to reset the module.

**Input**
* Say the color of each wire, in order of the numbers on the left, as well as the letter on the right side.
* Say next at the start of your input to let the bot know to proceed to the next stage.

**Output**
* The bot will respond back with which wires to cut.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194783938-087610f6-77f8-4938-a305-d7ff898efac3.png" width="250" height="250" />  

**Input**: Sequence, Black A, Red B.  
**Output**: Cut, Don't Cut.  
_Depends on prerequisite stages._

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->

<details>
  <summary>Memory</summary>  

## Memory 

**Default Keywords**
* Memory 

**Prerequisites**
* Nothing

**Description**
* A number display and four buttons with numbers are shown.
* There's five stages to this module, which are all reliant on previous stages.
* Say Memory Reset to reset the module.

**Input**
* There are five numbers to input. Display number, then from left to right, all of the button numbers.
* Say next at the start of your input to let the bot know to proceed to the next stage.

**Output**
* The bot will respond back with which button to press.

**Example**  
<img src="https://user-images.githubusercontent.com/75509898/194783785-0c39c450-e920-4d17-ad97-033f978d6e16.png" width="250" height="250" />  

**Input**: Memory, four two four three one.  
**Output**: Press [button label].  
_Depends on prerequisite stages._

</details>

<!----------------------------------------------------------------------------------------------------------------------------------->