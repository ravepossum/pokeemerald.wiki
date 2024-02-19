
# Intro
This page will discuss some common errors that occur when working on the pokeemerald decomp. I'll dissect the meaning and explain the ways in which they're typically addressed.

# Identifier Undeclared

## Example
```
src/battle_script_commands.c: In function `Cmd_moveend':
src/battle_script_commands.c:5535: `BattleScript_MyNewEffect' undeclared (first use in this function)
src/battle_script_commands.c:5535: (Each undeclared identifier is reported only once
src/battle_script_commands.c:5535: for each function it appears in.
```

## Meaning
This means the function or variable mentioned is not recognized by the compiler. This could be for a handful of reasons like:
- A typo in the name
- Never declaring the function
- Not including the right header file

## Potential Solutions
- Double check the function or variable name for typos anywhere it is mentioned
- If this is in code you found elsewhere (via `git pull` or copy/paste for example), make sure you also find the declaration and definition in the source and place that in your code as well.
- Find the header (.h) file the function or variable is declared in and add an include statement for it at the top of your .c file: `#include "<file_name>"` where <file_name> is the relevant header file's name.

