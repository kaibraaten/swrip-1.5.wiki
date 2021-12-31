# Introduction

While I try to preserve the original gameplay as much as possible, I have made certain changes where I felt the original was too weird or unbalanced. Also, since I operated an SWRiP based mud in the past, I have a good sense of what simply doesn't work very well.

Some of these changes don't actually concern gameplay at all, but rather are enhancements of immortal commands. I put them in this document anyway.

In most cases it's possible to revert to the original behavior (I call this "legacy behavior" from now on) without recompiling as described below.

# Clans/guilds

In my experience the original clan system has a few problems. In some cases a clan leader will feel he/she owns the clan and do things like spending all the money on themselves. In other cases the players simply don't feel they own the clan at all.

Having premade clans for the players to join is very uncommon outside MUDs, usually the players can start their own guilds. And this is exactly what I've done here.

Aside from what's described in this text, guilds behave like normal subclans.

### Guild affiliation

You'll notice that there are in fact three premade clans in the game. These are "The Empire", "The Rebel Alliance", and "Independent Factions". Any guild started by players must be a subclan of one of these. This affects what ships a guild can own, how enemy mobs react, and what backup mobs are spawned when using certain leadership skills. Also you can treat all subclans uniformly in scripts if needed. There may be other consequences that I don't remember right now.

It's currently not possible to change a guild's affiliation.

### How to start a guild

Anyone can start a new guild with the `startguild` command. The syntax is:

`> startguild <imperial|rebel|independent> <guild name>`

Starting a guild costs money. The price is defined in `clan.hpp` with the `GUILD_PRICE` constant. At the time of writing the price is 100,000 credits.

### How to join a guild

It's not possible for a player to freely join another guild. Instead the guild leader can `induct` people, or `empower` other guild members to have this ability.

In the current code the `induct` command will make the target player a member whether they want to or not. This is not a very good solution of course. They can `resign` at a whim, but a better solution would be either of:

1. Player applies to be a member, and the application is approved by guild leader.
2. Guild leader invites, and player accepts.

Personally I prefer the first solution, and perhaps I'll get around to coding it at some point.

### Reverting to legacy behavior

Currently this is not supported. I may or may not fix that at some point in the future.

### Ideas for further enhancements

* Application-based membership
* Ability to delete guild
* Automatic deletion of inactive guilds

# Hunger/thirst

Since most players hate hunger and thirst, and since it's only common in survival games, I have disabled this system.

### Reverting to legacy behavior

You can toggle this behavior with `cset disable_hunger` if you want.

# Permadeath

Permadeath always was a huge source of conflict between players, and frequently resulted in a lot of extra work for immortals. I have disabled permadeath.

### Reverting to legacy behavior

`> cset permadeath`

# Drop equipment on defeat

In the original code you would drop all your equipment when defeated, even when not killed. This always seemed weird to me, and I haven't seen anything like this in non-mud games, so I disabled it. The effect of being defeated now is that your equipment is unequipped, but otherwise stays in your inventory. If you actually die (as opposed to stunned/incapacitated/etc) your equipment will be transferred to your corpse.

### Reverting to legacy behavior

`> cset drop_on_defeat`

# Choose Jedi on character generation

This is the original SWR behavior. SWRiP, and indeed most MUDs I know of, have removed this option because they want the Force to be rare. I have changed back to stock SWR behavior.

It's still possible to roll the Force randomly like before. And for the record, the chance is 2.5%, and the Frc stat is randomized.

People who pick Jedi at character generation will always have 20 in the Frc stat. It would be unfair if people could get a useless character if they have bad luck.

### Reverting to legacy behavior

`> cset can_choose_jedi`

# Race selection on character generation

In legacy SWRiP the choice of races is huge. I felt that trimming it down was better. I went for races that appear in the original trilogy. The current selection is:

* Human
* Wookiee
* Twi'lek
* Rodian
* Mon Calamari
* Trandoshan
* Sullustan
* Ithorian

### Changing the selection

This requires recompiling. You must change the race table. It's called `RaceTable` and you find it in `const.cpp`. For each element you'll see that the final data member is a boolean. Setting it to `true` will make it possible to choose that race.

### Reverting to legacy behavior

`> cset extended_race_selection`

# Multiplaying

There are many reasons to disallow multiplaying and I understand why many MUD operators don't like it. However, nowadays a MUD is lucky to have a handful of players, so I felt that it's better to allow multiplaying.

### Reverting to legacy behavior

`> cset allow_multiplaying`

# Deprecated commands

| Command                      | Reason                                                                    |
| ---------------------------- | ------------------------------------------------------------------------- |
| massign, oassign and rassign | Kind of pointless really. Just use `vassign` instead. The code is still present, just commented out if you want to use them.|
| loadarea                     | Prototype areas are now always loaded.|
| unfoldarea                   | This command makes no sense with the new area loading code.|

# Pets

You can now use the `order` command on pets, even when they're not following you. This is so that you can make them follow you if they're not currently doing so.

# Player homes

Player homes have been enhanced with some additional features, and the new implementation is cleaner. The main issue with the original code is that when a player buys a home, the original area is permanently changed. The relevant room has its room title and room flags altered. This is very inconvenient when you want to free up homes occupied by inactive or deleted players.

In the new implementation the original room is untouched. Instead, certain things, like room name, description and flags, are overridden dynamically. Homes are stored in the `data/homes` directory.

The basic features of a player home is that it allows one to quit there (courtesy of the Hotel flag), and that you can store items on the floor. Additionally there is now an `UPGRADEHOME` command which can be used to unlock additional features:

* Factory: Adds the `factory` flag to the home allowing you to craft items there.
* Refinery: Adds the `refinery` flag so you can refine spice.
* Residents: Allows you to use the `ADDRESIDENT` and `REMOVERESIDENT` commands on the home.
* Decorate: Allows you to use the `DECORATE` command to change room name and description.

You can own one home, but you can be resident at several. The difference between an owner and a resident is that the owner has access to the `SELLHOME`, `UPGRADEHOME`, `ADDRESIDENT`, `REMRESIDENT` and `DECORATE` commands.

There's also a new `HOMESTAT` command that shows some info about the home.

When the mud is booted all the homes in `data/homes` are preloaded. This means that they are partially loaded. The data that is preloaded is room name (so the room exits into the home looks right in the game world) and the list of residents. When someone from the list of the residents enters the game, the rest of the data is loaded, which includes flags, room description and stored items.

# MudProgs

I've added some [[mudprog extensions|Mudprog extensions]] to make scripting a little nicer.

# Descriptions for the lazy

People often tell you that no two rooms should have the same description. Personally I think it's ok in some cases, but never in adjacent rooms, because
then you don't get any sense of moving anywhere.

However you feel about it, here's a handy little addition I made. If you write ``#<vnum>`` in the room description (and nothing else) you'll actually see \<vnum\>'s description when you type ``look``. So if you're in room 123, and you write ``#120`` in the room description, then you'll actually see room 120's description when standing in 123. If you edit 120's description, then the new version is automagically displayed instead. Great for sewers, deserts and other such places where identical room descriptions may be acceptable.

# Top level

Players' level is considered equal to his/her highest level ability. So if the ability they have highest level in is combat, and that level is 50, then the character is considered level 50.

I have changed this behavior. I think it makes more sense if the level is based on the character's main ability class instead. So take the same scenario with combat level being 50. But now we make the character an engineer, and give them level 35 in engineering. Now they're considered level 35 because engineering is that character's main ability class, even if combat has higher level.

### Reverting to legacy behavior

`> cset toplevel`

# Room tags

It's now possible to add a tag to a room and then refer to that tag instead of vnum in various commands.

### Adding and removing tags

Use the `redit` command for this. For instance `redit tag LarsHomestead` or `redit tag none`.

### Displaying tags

If you do `rlist tags` you'll get a list of the rooms that have tags in your current (assigned) area. The `rstat` command will show the tag of the current room.

### Using tags

To use a tag where you'd normally use a vnum, just prefix the tag with a hash character. For instance `#LarsHomestead`.

### Supported commands

Immortal commands:
* goto
* at
* transfer

MudProg commands:
* mpgoto
* mpat
* mpclosepassage
* mpopenpassage
* mptransfer

Impscript functions:
* getroom()
* spawnobj()
* spawnmob()

For instance: `mptransfer $n #LarsHomestead`
