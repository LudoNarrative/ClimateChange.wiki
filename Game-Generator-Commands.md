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

game.input.activePointer.isDown
```
control_event(button(mouse_button,held))
```

game.input.onDown.add(doSomething, this);
```
control_event(button(mouse_button,pressed))
```


Moves ENTITY forward (in it's local frame - based off of rotation) 
LOCAL (forward, backward, left, right)
GLOBAL (north, south, east, west)
```
moves(ENTITY, forward)
```

game.time.events.loop(Phaser.Timer.SECOND * DURATION, CALLBACK, this); //if loop
game.time.events.add(Phaser.Timer.SECOND * DURATION, CALLBACK, this);  //if single
CALLBACK is a combination of the other preconditions and results wherever, the timer is referenced via
timerElapsed(TIMER_ID)
...

if (PRECONDITIONS){
   RESULTS
}
```
timerLogic(TIMER_ID,DURATION,loop|single)
```

Produces a Phaser.Point that represents the collision normal between the two entities
Phaser.Point.normalize(new Phaser.Point(E1.x-E2.x,E1.y-E2.y))
```
collision_normal(ENTITY1,ENTITY2)
```


tempDot = E1.velocity.x*VECTOR.x + E1.velocity.y*VECTOR.y
E1.velocity.x  -= 2 * tempDot * normal.x;
E1.velocity.y  -= 2 * tempDot * normal.y;
```
reflect_velocity(ENTITY1,VECTOR)
```

Requires an overlaps precondition.  Instead of Phaser.Physics.Arcade.overlaps being called Phaser.Physics.Arcade.collide is called.
```
apply_restitution(ENTITY1,ENTITY2))
```

ENTITY.immovable = True
```
static(ENTITY)
```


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


