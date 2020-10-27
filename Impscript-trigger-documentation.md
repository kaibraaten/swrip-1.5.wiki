## Introduction

To make integration as unintrusive as possible, I chose to piggyback onto the existing trigger functions from the legacy mudprog system rather than introducing new code in every place a trigger is called.

## Mob event handler function signatures

### ENTRY_PROG

Mob enters a room.

```python
def on_entry(mob, room):
    pass
```

### GREET_PROG and ALL_GREET_PROG

Actor enters room that mob is in.

```python
def on_greet(mob, actor):
    pass
```

### FIGHT_PROG

Mob is fighting actor.

```python
def on_fight(mob, actor):
    pass
```

### DEATH_PROG

Mob is killed.

```python
def on_killed(mob, killer):
    pass
```

### RAND_PROG

Called every 4 seconds.

```python
def on_rand(mob):
    pass
```

## Object event handler function signatures

### RAND_PROG

Called every ```range(52, 87)``` seconds (average 70).

```python
def on_rand(obj):
    pass
```

### WEAR_PROG

Actor wears obj. Important: The script is executed after the actor has successfully worn it, not before.

```python
def on_wear(obj, actor):
    pass
```
