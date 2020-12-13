## Introduction

To make integration as unintrusive as possible, I chose to piggyback onto the existing trigger functions from the legacy mudprog system rather than introducing new code in every place a trigger is called.

Adding a trigger is no different from before. You use ``mpedit``, ``opedit`` and ``rpedit`` just the way you're used to. But when dropping into the editor you will be writing an Imp script instead of a mudprog. Inside that script you must have a function with the correct name and signature for the trigger type you're adding. These are documented below.

Example:
We want to add some spice when a character wears a particular belt. Let's say this belt has vnum 123.

``> opedit 123 add wear 100``

In the editor you will do this:
```python
def on_wear(obj, actor):
    wait(1.0) # wait 1 second before continuing
    echo(actor, str(obj) + " feels a bit tight around your waist.")
```

And that's all there is to it. If you don't add a function with the correct name and signature then you will get a runtime error.

Oh, and by the way. The old mudprogs still work, but you can't add new ones. Any new trigger script you add will be interpreted as an Imp script. You can still edit existing mudprogs, though.

## Mob event handler function signatures

#### ENTRY_PROG

``mob`` enters ``room``.

```python
def on_entry(mob, room):
    pass
```

#### GREET_PROG and ALL_GREET_PROG

``actor`` enters room that ``mob`` is in.

```python
def on_greet(mob, actor):
    pass
```

#### FIGHT_PROG

``mob`` is fighting ``actor``.

```python
def on_fight(mob, actor):
    pass
```

#### DEATH_PROG

``mob`` is killed.

```python
def on_death(mob, killer):
    pass
```

#### RAND_PROG

Called every 4 seconds.

```python
def on_rand(mob):
    pass
```

#### BRIBE_PROG

``actor`` gave ``amount`` credits to ``mob``. Required amount is already defined in the trigger, so why have it as a parameter here? Because the trigger will execute the script on any amount >= the required amount. By having it as a parameter to ``on_bribe`` you get more possibilities, such as different reactions for different amounts given.

```python
def on_bribe(mob, actor, amount):
    pass
```

#### HITPRCNT_PROG

When reaching a certain hit percent (as defined in the trigger) while fighting ``enemy``, ``mob`` will execute this script. It will be executed every combat round as long as ``mob``'s hit percent it below the treshold.

```python
def on_hitpercent(mob, enemy):
    pass
```

#### GIVE_PROG

``actor`` gave ``obj`` to ``mob``. Tip: Use ``all`` as trigger argument then check for correct object in the script instead of relying on object name, which is very error prone.

```python
def on_give(mob, actor, obj):
    pass
```

#### SPEECH_PROG

``mob`` reacts to ``actor`` saying ``txt``.

```python
def on_speech(mob, actor, txt):
    pass
```

#### SCRIPT_PROG

In legacy mudprogs the script will be executed one line at a time, every 4 seconds. In Impscript it does not execute one line at a time, so this trigger is not supported. However, you can use the SPAWN_PROG trigger combined with the ``wait()`` function to achieve the same effect. Here's an example from the newbie school:

```python
def on_spawn(mob):
    messages = ["My brother is dead.", "Killed by a stray blaster shot.", "If only he had made a clone."]
    idx = 0

    while True:
        say(mob, messages[idx % len(messages)])
        idx = idx + 1
        wait(4.0)
```

#### HOUR_PROG

*Must look into this trigger.*

```python
def on_hour(mob):
    pass
```

#### TIME_PROG

*Must look into this trigger.*

```python
def on_time(mob):
    pass
```

#### SPAWN_PROG

Called when ``mob`` (re)spawns.

```python
def on_spawn(mob):
    pass
```

## Object event handler function signatures

#### RAND_PROG

Called every 52-87 seconds (70 average, aka a "tick").

```python
def on_rand(obj):
    pass
```

#### WEAR_PROG

``actor`` wears ``obj``. Important: The script is executed after the actor has successfully worn it, not before.

```python
def on_wear(obj, actor):
    pass
```

#### REMOVE_PROG

``actor`` removes ``obj``, ie. unequips it. Important: The script is executed after the actor has removed it, not before.

```python
def on_remove(obj, actor):
    pass
```

#### USE_PROG

``actor`` uses ``obj``. If used on a character, ``victim`` will be that character, otherwise it will be ``None``.
If used on another object, ``otherobj`` will be that object, otherwise it will be ``None``. This is relevant
for things that can have target. Devices can be used on both characters and objects. Staffs and wands can be
used on characters. Any other item type that triggers USE_PROG will only use ``obj`` and ``actor``.

```python
def on_use(obj, actor, victim, otherobj):
    pass
```

#### EXA_PROG

``actor`` examines ``obj``.

```python
def on_examine(obj, actor):
    pass
```

#### SAC_PROG

``actor`` junks ``obj``. Only used in ``do_junk``, which is currently a level 105 command.

```python
def on_junk(obj, actor):
    pass
```

#### DAMAGE_PROG

``obj`` takes damage.

```python
def on_damage(obj):
    pass
```

#### REPAIR_PROG

``obj`` was repaired at a repairshop.

```python
def on_repair(obj, owner):
    pass
```

#### DROP_PROG

``obj`` was dropped by ``actor``.

```python
def on_drop(obj, actor):
    pass
```

#### ZAP_PROG

``obj`` zapped ``actor``. "Zap" means that the actor is forced to drop the object. This can happen if the character is evil, and the object has the anti-evil flag. Same thing with good and neutral. This can happen when trying to equip the object. It can also happen if the actor's alignment changes during combat.

```python
def on_zap(obj, actor):
    pass
```

#### GREET_PROG

``actor`` enters room where ``obj`` is located. It will ONLY be executed if the object is in the room itself. It will NOT be executed if the object is in someone's inventory.

```python
def on_greet(obj, actor):
    pass
```

#### GET_PROG

``actor`` picks up ``obj``.

```python
def on_get(obj, actor):
    pass
```

#### PUSH_PROG

``actor`` pushes ``obj``, where ``obj`` is a switch, lever, pullchain or button. Will only execute if the object is in the "down/out" state.

```python
def on_push(obj, actor):
    pass
```

#### PULL_PROG

``actor`` pulls ``obj``, where ``obj`` is a switch, lever, pullchain or button. Will only execute if the object is in the "up/in" state.

```python
def on_pull(obj, actor):
    pass
```

#### SPEECH_PROG

``obj`` reacts to ``actor`` saying ``txt``.

```python
def on_speech(obj, actor, txt):
    pass
```

#### SPAWN_PROG

Called when ``obj`` (re)spawns.

```python
def on_spawn(obj):
    pass
```

## Room event handler function signatures

#### LEAVE_PROG

``actor`` leaves ``room``. Important note: The script is executed BEFORE the character leaves, so he/she is actually still in the old room.

```python
def on_leave(room, actor):
    pass
```

#### ENTER_PROG

``actor`` enters ``room``.

```python
def on_enter(room, actor):
    pass
```

#### SLEEP_PROG

``actor`` goes to sleep in ``room`` using the ``sleep`` command.

```python
def on_sleep(room, actor):
    pass
```

#### REST_PROG

``actor`` starts resting in ``room`` using the ``rest`` command.

```python
def on_rest(room, actor):
    pass
```

#### RFIGHT_PROG

``actor`` is fighting in ``room``. Executed every combat round.

```python
def on_fight(room, actor):
    pass
```

#### RDEATH_PROG

``victim`` was killed by ``killer`` in ``room``.

```python
def on_death(room, victim, killer):
    pass
```

#### RAND_PROG

Will only trigger if there's a player character in the room. Called every 52-87 seconds (70 average, aka a "tick").

```python
def on_rand(room):
    pass
```

#### SPEECH_PROG

``actor`` says ``txt`` in ``room``.

```python
def on_speech(room, actor, txt):
    pass
```

#### HOUR_PROG

*Must look into this trigger.*

```python
def on_hour(room):
    pass
```

#### TIME_PROG

*Must look into this trigger.*

```python
def on_time(room):
    pass
```

#### SPAWN_PROG

Called when ``room`` spawns. In other words, it's called exactly once just after mud has booted.
Why is this useful? It can be used in plugins to, say, create exits to other areas. And I'm
sure someone will find other creative uses.

```python
def on_spawn(room):
    pass
```
