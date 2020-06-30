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

# Weapon and armor balance

Builders can freely set stats on weapons and armor, which means they vary wildly. Obviously this isn't a good situation. I propose having a standard for each weapon type. Then builders could adjust it in a ovalue. That ovalue would be a percentage of default damage such that 100% is standard, 50% is half damage, and 200% is double damage. The same concept could be used for armor.

# Newbie equipment per class

Rather than everyone getting a vibro-blade and a glowrod, I propose players get some starting equipment appropriate to their class. For instance, an engineer would get a toolkit. The combat class may get a blaster and some very basic armor. Jedi may get a practice lightsaber (up for debate of course).

# Newbie friendly starter area

Let's face it. Starting out is brutal. You get out of the newbie academy, and unless you're already intimately familiar with the MUD, you have absolutely no idea what you're supposed to do. Where do you get your first skills as a smuggler or diplomat? Or as an engineer? Only combatants have it easy. For everyone else you'll have to search the entire game world just to learn some skills.

Instead, I propose expanding Tatooine for this purpose. All players would go there after newbie school. There would be teachers for ALL classes, but only up to a certain level. The planet would need to have enough content to keep players occupied for a while. Whether the area is designed for levels 1-10 or 1-20 (or even 1-30) is a matter of debate.

Why Tatooine? Because it seems every Star Wars hero starts out on some desert planet.

Additionally it might be a good idea if they get a datapad with some pointers on how to get started with their class.

# Pet woes

### Status quo

The pet system is kinda incomplete. Here's how it currently works. You go to a pet shop. You buy the pet. The pet mobile is created, follows you, and it gets affected by charm. When you quit, the pet is saved in the pfile. Its current location is also saved. Next time you log on, your pet is loaded and placed into the room where it was saved, which may or may not be your current room. If it's in the same room as you when loaded, then it automatically follows you.

Here's the biggest issue: If the pet for some reason stops following you then there's no way for you to make it follow you again. So as you probably already have derived from this, if the pet is loaded into a different room than you, then it will no longer follow, and you can't make it to follow. I have solved this by altering the `do_order()` command so that it always works on pets. That way you can order it to follow you.

The next problem is that it will be hard to find your pet if you don't remember where it was last time quit the game. A possible solution would be to move the pet to the player's home if they're loaded into different rooms. But what then if the player has no home?

### Minor enhancements

The following is a list of ideas that will not alter gameplay significantly. There's a good chance I'll implement these.

* Ability to have multiple pets.
* Ability to summon and dismiss pets to make it easier to manage multiple pets.

### Major enhancements

The following things will probably never be implemented.

* Ability to level up pets
* Combat roles for pets. For instance you could have a tank pet that can hold the enemy's attention. This could be implemented trivially by using the `rescue` command from a specfun, or even a mudprog. 

# User accounts

I love having user accounts and I think any mud should have them. It's good to have access to all your characters in a single place. What if you forget the exact name of one of your characters? Then you're out of luck without a user account system.
