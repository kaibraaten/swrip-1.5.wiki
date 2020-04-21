# Introduction

While I try to preserve the original gameplay as much as possible, I have made certain changes where I felt the original was too weird or unbalanced. Also, since I operated an SWRiP based mud in the past, I have a good sense of what simple doesn't work very well.

In most cases it's possible to revert to the original behavior (I call this "legacy behavior" from now on) without recompiling as described below.

# Clans/guilds

In my experience the original clan system has a few problems. In some cases a clan leader will feel he/she owns the clan and do things like spending all the money on themselves. In other cases the players simply don't feel they own the clan at all.

Having premade clans for the players to join is very uncommon outside MUDs, usually the players can start their own guilds. And this is exactly what I've done here.

Aside from what's described in this text, guilds behave like normal subclans.

### Guild affiliation

You'll notice that there are in fact three premade clans in the game. These are "The Empire", "The Rebel Alliance", and "Independent Factions". Any guild started by players must be a subclan of one of these. This affects what ships a guild can own, how enemy mobs react, and you can treat all subclans uniformly in scripts if needed. There may be other consequences that don't remember right now.

It's currently not possible to change a guild's affiliation.

### How to start a guild

Anyone can start a new guild with the `startguild` command. The syntax is:

`> startguild <imperial|rebel|independent> <guild name>`

Starting a guild costs money. The price is defined in `clan.hpp` with the `GUILD_PRICE` constant. At the time of writing the price is 100,000 credits. If you set it to a negative value it will be caught by an assert in DEBUG builds.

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
* Automatic deletion of guilds with no activity for a certain period
