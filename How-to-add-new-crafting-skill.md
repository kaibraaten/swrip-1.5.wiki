**This page is a work in progress. You may prefer to simply study the provided crafting skills to figure out how to create skills. I recommend looking at `src/commands/makeglowrod.cpp` for a simple example. Then check out `src/commands/makelightsaber.cpp` to see a skill using more custom behavior.**

# Background

In the original SWRiP code all crafting skills shared a similar structure. This led to a lot of code duplication.

To make life a little nicer I identified the common code and created a more generic crafting engine. The solution is similar to the [[template method pattern|https://en.wikipedia.org/wiki/Template_method_pattern]]. When I originally developed this code I used plain C, so it's not as elegant as I'd like. But still better than the original in my opinion.

# General crafting algorithm

1. Parse input from user. If it's somehow invalid, report error and abort.
2. Check requirements. If any of the following checks fail, report error and abort.
    1. Check room flags in case skill requires being in factory or refinery.
    2. Check that materials are present.
    3. Do skill roll and check that player has high enough skill to succeed.
    4. Do any custom requirements checks per skill.
3. Add timer to player to simulate crafting being in progress. If player does any input before the timer is up, then abort.
4. After timer has elapsed, check materials again in case something went missing while crafting (for instance someone pickpocketed your materials).
5. Do another skill roll because it's possible to complete the crafting procedure but still fail.
6. Create the item.
7. Set the item's stats.
8. Put item into player's inventory.
9. Do any cleanup or other custom steps.
10. Done.

At various points in the above algorithms there are event hooks where you can provide your own code to give the skill custom behavior.

# Event hooks

For each of the below events you can provide a function that serves as an event handler. When an event occurs, your function is called. When you register an event handler you can optionally provide your own user data. This user data will be passed as argument when your event handler is called.

### InterpretArguments

This event is raised in step 1 in the algorithm. Some skills may require command line arguments for some reason and you can check this here.
