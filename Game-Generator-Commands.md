## Overview
This page defines the ASP commands that are produced by the game generator.

## TODO: add default variable values (e.g., "low" = 1).

## Commands
Declare an entity variable that is named "e1".
```
entity(e1)
```

Declare a resource variable that is named "r1".
```
resource(r1)
```

Set a variable named "r1" to a value of "low".
```
set(r1, low)
```

Set the image for an entity "e1" to be "star".
```
set_sprite(e1, star)
```

Declare that an entity "e1" is draggable.
```
controlLogic(draggable(e1))
```

## TODO: Adam, please add more commands here! 👍 

## Sample ASP Game
```prolog
resource(r1).
initialize(set(r1, low)).

entity(e1).

resource(health(e1)).
initialize(set(health(e1), 100)).
initialize(set_sprite(e1, square)).

precondition(le(r1, med), o1).
precondition(gt(health(e1), 0), o1).
result(o1, increase(r1, low)).
result(o1, decrease(health(e1), 1)).
```


