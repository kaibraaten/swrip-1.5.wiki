# Introduction

While this project is about refactoring, I've also done certain [[changes in gameplay|Changes in gameplay]]. These can mostly be reverted easily with the flip of a switch.

That said, there are a few things I would personally want to change. These are fairly modest changes that won't seriously alter SWRiP's spirit. Whether I actually go through with any of them remains to be seen.

# Merge Leadership and Diplomacy classes

These are easily the most useless and least popular classes. Merging them into a single class would probably be a good move.

# Starship templates

Building ships for players is quite a chore. If you have small staff it's a bad situation. A better idea is to create templates which are instanced when players buy them. This is just like mobs and objects where you have a prototype from which instances are created.

SWRiP 2.0 already has some support for this. SWFotE also have such a system in place. Both have the problem that you must create the template files by hand, then pray you didn't make a mistake. A superior solution is to allow immortals to create templates (or prototypes if you want to call it that) dynamically within the game. I did this in a MUD I used to work on, and it made things much more convenient.

The idea is that you build a prototype the same way you usually build a ship. Then you can copy it to create instances.

# Player home templates

Player homes are a scarce commodity because they have to be built manually, just like ships. But in many ways the situation is even worse with homes. A player home is a normal room (or collection or rooms) with an exit to the rest of the shared game world, usually a room called "hallway". A room has 10 exits (n, ne, e, se, s, sw, w, nw, u, d). As such, a hallway can at most connect 9 player homes, since 1 exit must lead out into the world. To be able to expand as homes are filled up, you'd need to reserve one direction for expansion. Now we're down to 8 apartments. In most cases having doors to apartments in the ceiling or on the floor is just bizarre, so then you're down to 6 apartments per hallway segment. In other words, you'd need to extend the hallway for every 6 player home being bought. Over time you might get very long such hallways, with a large part of the rooms being occupied by inactive players. And of course you'll have to remember to make sure you always have spare rooms so that players can get a home when they want it.

Moving on from that long tirade, I propose doing something similar to ship templates. Create a few prefabricated houses which serve as prototypes. Then, as a player buys a home, that house is copied down to every detail and instanced in the game world. That solves the problem of having to build new homes all the time. The second problem is how they're linked to the game world. We don't want the situation where we must extend the "hallway" (or whatever you'll call it). I propose that you have a sort of lobby room (or street, or whatever) that acts as a teleporter into homes. Then you could for instance do `enter <name>` to go to the correct home. Or perhaps push a button. Or perhaps something entirely different.

