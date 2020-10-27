## Introduction

To make integration as unintrusive as possible, I chose to piggyback onto the existing trigger functions from the legacy mudprog system rather than introducing new code in every place a trigger is called.

## Mob event handler function signatures

### ENTRY

Mob enters a room.

```python
def on_entry(mob, room):
    pass
```

### GREET and ALL_GREET

Someone enters room that mob is in.

```python
def on_greet(mob, actor):
    pass
```
