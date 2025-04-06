# Rooms

[Top](./)

```python
class Exit:
	def __init__(self, destination, location):
		self.location = location # Room
		self.destination = destination # Room
```

```python
class Room:
	def __init__(self, name="A Room", description=None, outer_description=None, exits={}, contents=[]):
		self.name = name
		self.description = description
		self.outer_description = outer_description
		self.exist = exits
		self.contents = contents

```

Look at [src/room.py](https://github.com/cagox/quest/blob/main/src/room.py) to see the current state of the source for these classes.


## About Rooms

Rooms are the locations that players can visit. They are containers that hold the players, exits, creatures, and any other objects that might exist in the world.

In this initial implementation I will be creating a grid of rooms, but the associated classes may be usable in other ways eventually as well, so I am not tying the room specific code to a grid. That will be handled by the World class.

## Class Room

The room class is pretty straight forward for the moment. There is some extra formatting code in it that could move to [src/util.py](https://github.com/cagox/quest/blob/main/src/util.py), but on the whole it has data members and methods to hold and create exits.

In the near future, the contents list will see use.

**Room**s basically have a name, a description, exits, and contents. There is also a second description that will be used when someone looks at an exit that goes to the room.

## Class Exit

Class **Exit** is even simpler. It just has a value to tell it where it is and where it is going.

