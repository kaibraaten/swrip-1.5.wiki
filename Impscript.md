# Introduction

I've always felt scripting is important in rpg type games. I've also always felt the mudprog language is very, uhm, underwhelming. To that end I started [[adding various extensions|Mudprog extensions]] to the language. But there's a limit to what I can do without rewriting the interpreter completely. And even if I did, the language itself is poorly designed, making it very hard to turn it into a proper programming language.

But then I took a course where we had to write an interpreter for a mini-version of Python. So I figured it might be nice to port this code to C++ and see if I can successfully integrate it into the mud. And that's exactly what I've done. I call the language Imp (Improved MudProgs). It's a subset of Python. You can [read more about it](https://github.com/kaibraaten/swrip-1.5/tree/master/libs/imp) in the Imp library section.

In the following we will discuss the mud-specific extensions to Imp.

# Performance

Since Impscript is a fully fledged programming language it allows you to do very advanced stuff. But realize that performance may be an issue if
you go overboard. So keep your scripts lightweight. Do the heavy lifting on the C++ side instead.

# Using Imp in triggers

This topic [[has its own page|Impscript trigger documentation]].

# Importing a script from another script

This is partially supported. Any scripts stored in the ``data/scripts`` directory can be imported. Let's say you have a file ``data/scripts/tools.py``. To access everything in that script use the following statement in your script:

```python
from tools import *
func_from_tools()
```

Why the odd syntax? This is to be compatible with Python. If we did just ``import tools`` then you would need to call code like this: ``tools.func_from_tools()``. But that isn't supported in Imp. By using ``from tools import *`` we get the result we want while staying compatible with Python.

Btw, you can have subdirectories so you can organize things as you want. For instance, if you have a script ``data/scripts/a/b/foo.py`` you could import that with ``from a.b.foo import *``


# Mud function library

The Imp standard library is [documented elsewhere](https://github.com/kaibraaten/swrip-1.5/tree/master/libs/imp). Let's talk about the mud library instead.

### addcredits(actor, amount)

Give ``actor`` some money.

### characters(room)

Get a list of all characters in a room.

```python
def on_rand(room):
    for ch in characters(room):
        if isnpc(ch):
            echo(ch, "You're a mobile.")
        else:
            echo(ch, "You're a player character.")
```

### count(object)

Return number of objects in a stack of objects. For instance: Character has "a medpac (3)" in inventory. This function would return 3.



### echo(target, message)

If ``target`` is a room, then ``message`` goes to everyone in that room. If ``target`` is a character, then ``message`` goes to that character only. ``message`` must be a string.

### echoaround(source, message)

If ``source`` is a character, then ``message`` goes to everyone else in the room. If ``source`` is an object and it is carried by someone, then ``message`` will go to them. If it's not being carried by anyone, but rather is in a room, then ``message`` goes to all characters in the room. If it's not being carried, and not in a room, then it must be inside another object, and nobody will receive the message. ``message`` must be a string.

### equip(actor, obj)

Make ``actor`` equip/wield ``obj``. ``actor`` must already have ``obj`` in inventory or a runtime error is raised.

### equipped(obj)

Return ``True`` if ``obj`` is equipped by someone. Otherwise return ``False``.

### error(message)

Abort the script and write ``message`` to the log.

### exit()

This overrides ``exit()`` from the standard library. That one would cause the entire mud to shut down. This replacement causes the script to abort instead, which is what you probably expect. Any arguments you give are ignored.

### getdata(actor, key)

Retrieve data that was previously stored with ``setdata()``.

### getroom(arg)

Return reference to a room object.

If ``arg`` is an integer then it is interpreted as a vnum. If there is no room with this vnum, then script is aborted with runtime error. This is because having scripts silently fail is a bad idea.

If ``arg`` is a string then it is interpreted as a tag.

If ``arg`` is a character then the character's location is returned.

If ``arg`` is an object, and that object is in a room, then return that room. If the object is being carried or is inside another object, then ``None`` is returned instead.

## interpret(actor, command)

Can be used to do actions that aren't directly supported by the scripting language. But be careful. You may not easily be able to determine the results of that action.

```python
def on_greet(mob, actor):
    if not isnpc(actor):
        interpret(mob, "tell " + str(actor) + " I don't know if you will receive this message.")
```

### isfighting(actor, enemy)

Return ``True`` if ``actor`` is currently engaged in combat against ``enemy``. Otherwise return ``False``.

### isjedi(actor)

Return ``True`` if ``actor`` is a Force user. In this context being a Jedi is defined as having frc stat > 0. Alignment is not a factor despite using the term "jedi".

### isnpc(actor)

Return ``True`` if ``actor`` is an NPC. Otherwise return ``False``.

### level(actor)

If ``actor`` is a player character, return level of his/her main ability. If immortal, then return immortal level. Otherwise, if NPC, return its normal level.

### log(message)

Write a message to the log channel. Does NOT abort the script.

### objects(entity)

If ``entity`` is a character, return list of all objects they carry. If ``entity`` is an object, then return list of all objects it contains. If ``entity`` is a room, return list of all objects in that room.

### objtype(obj)

Return item type of ``obj`` as a string.

### random(list)

Pick a random element from a list. Combine with the ``range()`` function to generate random numbers.

```python
   words = ["sheep", "are", "wooly"]
   a = random(words)
   percent = random(range(1, 101))
```

### say(actor, text)

Make ``actor`` say ``text``.

### setdata(actor, key, value)

This will store Imp values on a character which later can be retrieved with ``getdata()``. In the case of player characters and pets the values are permanent. In the case of regular mobs, the values live until the mob dies, or a reboot.

``value`` can be a None, bool, integer, float, string, list or dictionary. If you try to save any other types you will get a runtime error. This works recursively, such that if ``value`` is a list or dict it must only contain valid types as well.

This feature is intended to be used for quests, but you can use it for anything you want of course. Be adviced that if ``key`` already exists then the new one will overwrite it. So put some effort into making keys unique.

See also ``getdata()``.

### skill(actor, skillname)

Return skill level that ``actor`` has in ``skillname``. If ``skillname`` doesn't exist then script aborts with runtime error.
For npcs the skill level is equal to that npc's level.

### spawnobj(vnum [, timer])

Create a new instance of an object. Note that the new object is not placed in the current room, since this scripting system has no notion of "current room". You'll need to place it with the ``transfer()`` function. Return a reference to this new object.

``vnum`` can also be a tag.

```python
def on_greet(mob, actor):
    obj = spawnobj(1234)
    transfer(obj, actor)
```

Note: The object is spawned in a dedicated room. By default this is vnum 4 in the core.lua area.

### spawnmob(vnum)

Create a new instance of a mobile. Note that the new mobile is not placed in the current room, since this scripting system has no notion of "current room". You'll need to place it with the ``transfer()`` function. Return a reference to this new mobile.

``vnum`` can also be a tag.

```python
def on_enter(room, actor):
    stormtrooper = spawnmob("stormtrooper") # Both tag and vnum are valid.
    transfer(stormtrooper, room)
```

Note: The mobile is spawned in a dedicated room. By default this is vnum 4 in the core.lua area.

### transfer(entity, container)

Move ``entity`` into ``container``. If ``entity`` is an object, then ``container`` can be a room, character, or another object.
If ``entity`` is a character, then ``container`` must be a room.

### type(variable)

Return the name of the type of ``variable``. This can be used to check the runtime type of a variable. Useful for functions that can support different types as parameter.

```python
a = "123"
b = 123
c = [1, 2, 3]

type(a) # returns "string"
type(b) # returns "int"
type(c) # returns "list"
```

### vnum(entity)

Get the vnum of npc, object or room. If used on a player it will return ``None``.

### wait(seconds)

Halts the script for a duration before moving on to the next statement. ``seconds`` must be a float. Values less than 0.25 are pointless since the game loop runs 4 times per second.

```python
def myfunc():
    wait(1.5) # waits one and a half second.
    wait(2) # Error! Must be a floating point number. Ie. 2.0.
```
