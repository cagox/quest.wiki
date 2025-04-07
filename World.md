[Top](./)

```python
from rooms import Room

class World:
    def __inti__(self, min_x=-5, min_y=-5, max_x=5, max_y=5, seen=False, visited=False):
        self.min_x = min_x
        self.min_y = min_y
        self.max_x = max_x
        self.max_y = max_y
        self.grid = [[Room() for i in range(self.rows())] for j in range(self.cols())]
        self.seen = seen
        self.visited = visited
	
    def rows(self):
        return (max_y - min_y)
    def cols(self):
        return (max_x - min_x)
		
	# These might not end up being used.
    def grid_x(self, world_x):
        return world_x + (0 - self.min_x)
    def grid_y(self, world_y):
        return world_y + (0 - self.min_y)

    def get_room(self, x int, y int):
        return self.grid[grid_x{x)][grid_y(y)]
```

## The World
The world is a grid of Room objects. Each room object has a "seen" and a visited member variable. These can be used for creating maps and such.

As most game maps are created on a grid that includes positive and negative coordinates, our **World** class has code in place to help us map our world grid to the array. For those who might be creating other types of games, the same kind of logic works well in any scenario where you need to plot an array of objects to "the real world."

## World Road Map
1. Implement class World.
2. Add "World Generation" code to randomly generate a navigable map.
3. Add World.update() that calls Room.update() on each of the rooms.
