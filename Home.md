# Quest (Text Based Game in Python)

## Introduction

Quest will be a text based game where the player types their commands into a text prompt, and the system tells them the results.

They will be able to move from room to room, and interact with items and creatures.

There may even eventually be level building features.

I will be creating other files in this folder to gather notes, and will update this file as the design comes together.

For the purpose of game system elements we will use stats and concepts from the FluxRPG role playing game system. The current iteration of the system **[can be found here](https://publish.obsidian.md/cagoxmedia/FluxRPG/FluxRPG)**

## The Wiki

I am going to start moving design docs and the like over here so that they are more easily accessible. In the near future, I will also move them from the main repo.


## Files

1. [Character](./Character)
2. [Rooms](./Rooms)
3. [World](./World)
4. [Game](./Game)

## Road Map

I foresee the following milestones. This may change as the project progresses of course.

1. ~~Initial Character implementation~~
2. ~~Initial room implementation.~~
3. ~~Initial Game Loop~~ and ~~the ability to look at the room.~~
4. ~~The ability to move between two rooms.~~
5. The World Grid. A map of rooms.
6. Items, and the ability to look at them and pick them up.
7. The ability to add challenges or locks on rooms.
8. More advanced map layout.
9. Map command or item.
10. multi-floor maps.

## Future Goals

* Once I have implemented the basic functionality, I may look at implementing verbs on objects, in a similar way to how it is done in [MOO](https://en.wikipedia.org/wiki/MOO). This will necessitate building up a more effective parser, as well as a basic core language for the parser.
