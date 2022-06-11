# Spoof Setup

## Once program is installed, follow these instructions.
Exits may be linked to the spoof program ($spoof) from a player, object, or
room, by doing this:
```
@action spoof = <object>
@link spoof $spoof
```

Unless a spoof action is on a room, it is always restrictrcted. A restricted
spoof can never begin with the name of a player and is enclosed in parentheses.

A spoof exit on a room can be set as follows:
```
spoof #free
spoof #restricted
spoof #message (some message with %m)
```
