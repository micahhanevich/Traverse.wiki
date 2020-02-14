**There are a number of performable commands in Traverse. This is an effective list describing each command, and what can be done with it.**

_Note: italicized  indicates optional params._

|  Command  |          Parameters          |Debug Only|
|:---------:|:----------------------------:|:-:|
|[Help](https://github.com/micahhanevich/Traverse/wiki/Commands#help)       |N/A                           | N |
|[Where](https://github.com/micahhanevich/Traverse/wiki/Commands#where)      |N/A                           | N |
|[Map](https://github.com/micahhanevich/Traverse/wiki/Commands#map)        |MapType                       | N |
|[Go](https://github.com/micahhanevich/Traverse/wiki/Commands#go)         |Direction                     | N |
|[Set](https://github.com/micahhanevich/Traverse/wiki/Commands#set)        |Value                         | N |
|[Test](https://github.com/micahhanevich/Traverse/wiki/Commands#test)       |Test                          | Y |

More details for each command below.

## Help
Prints a list of commands that are available.

## Where
Describes what biome you are currently in.

## Map
Prints out the map as you've explored so far.

## Go
Moves in one of the cardinal directions. Moves time forward by 3.

|Params|Use|
|:----------:|:--------------------------|
|North, N    |Moves your character North |
|South, S    |Moves your character South |
|East, E     |Moves your character East  |
|West, W     |Moves your character West  |

## Set
Sets a background value. **Can cause problems, as changing one value does not change other needed values for certain operations, which can possibly cause errors or a crash.**

|1st Params|2nd Params|3rd Params|Use|
|:---------------:|:-------------------------------------:|:--------------------------------------:|:-----------------------|
|Txtspd, Textspeed|Slow, S, Normal, N, Fast, F, Instant, I||Sets how fast text scrolls.|
|Text             |Speed                                  |Slow, S, Normal, N, Fast, F, Instant, I|Sets how fast text scrolls.|
|History          |_True, T, False, F_                    ||Sets if you can see command history.|
|Debug            |||                                      Toggles Debug Mode on/off.|

## Test
Tests different functions / methods in the code. **Only available in Debug Mode**

|Params|Use|
|:----------:|:--------------------------|
|Genbiome|Tests the genbiome function|
|Gridloc|Tests the player's gridloc|
|Debug|Tests the Debug Mode|