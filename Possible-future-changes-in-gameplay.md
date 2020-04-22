# Introduction

While this project is about refactoring, I've also done certain [[changes in gameplay|Changes in gameplay]]. These can mostly be reverted easily with the flip of a switch.

That said, there are a few things I would personally want to change. These are fairly modest changes that won't seriously alter SWRiP's spirit. Whether I actually go through with any of them remains to be seen.

# Merge Leadership and Diplomacy classes

These are easily the most useless and least popular classes. Merging them into a single class would probably be a good move.

# Starship templates

Building ships for players is quite a chore. If you have small staff it's a bad situation. A better idea is to create templates which are instanced when players buy them. This is just like mobs and objects where you have a prototype from which instances are created.

SWRiP 2.0 already has some support for this. SWFotE also have such a system in place. Both have the problem that you must create the template files by hand, then pray you didn't make a mistake. A superior solution is to allow immortals to create templates (or prototypes if you want to call it that) dynamically within the game. I did this in a MUD I used to work on, and it made things much more convenient.

The idea is that you build a prototype the same way you usually build a ship. Then you can copy it to create instances.
