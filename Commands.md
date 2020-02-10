# Commands
There are a number of performable commands in Traverse. This is an effective list describing each command, and what can be done with it.

Note: [] lists required args, <> lists optional paremeters.

|  Command  |          Parameters          |Debug Only|
|:---------:|:----------------------------:|:-:|
|Help       |N/A                           | N |
|Where      |N/A                           | N |
|Map        |MapType                       | N |
|Go         |Direction                     | N |
|Set        |Value                         | N |
|Test       |Test                          | Y |

More details for each command below.

## Help
Prints a list of commands that are available.

## Where
Describes what biome you are currently in.

## Map
Prints out the map as you've explored so far.

## Go
Moves in one of the cardinal directions. Moves time forward by 3.

Parameters:
* Go [North, N]
* Go [South, S]
* Go [East, E]
* Go [West, W]

## Set
Sets a background value. **Can cause problems, as changing one value does not change other needed values for certain operations, which can possibly cause errors or a crash.**

Parameters:
* Set [Txtspd, Textspeed] [Slow, S, Normal, N, Fast, F, Instant, I]  -  Sets how fast text scrolls.
* Set [Text] [Speed] [Slow, S, Normal, N, Fast, F, Instant, I]
* Set [History] <True, T, False, F>                                  -  Sets if you can see command history.
* Set [Debug]                                                        - Toggles Debug Mode on/off.

## Test
Tests different functions / methods in the code. **Only available in Debug Mode**

Parameters:
* Test [Genbiome]                                                    - Tests the genbiome function
* Test [Gridloc]                                                     - Tests the player's gridloc
* Test [Debug]                                                       - Tests the Debug Mode