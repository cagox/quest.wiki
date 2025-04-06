# The Character Sheet

[Top](./)


The Character class will be a core component of designing the player character and eventual creatures.

The class itself has already changed from the original design doc, so I am not going to copy and paste that blog block of data here. Instead I will talk a bit about what the classes are intended to do. You can get a better idea of what the code actually looks like by just looking at the code.

Take a look at [src/character.py](https://github.com/cagox/quest/blob/main/src/character.py) to see what we are talking about here.

This file currently holds two classes: **Character** and **AbilityScore**

I made this decision because it lets us think of abilities scores as objects that have their own data that can be manipulated through the object. It lets us move quite a bit of logic out of the Character class directly.

Overall, the classes are designed to be reusable, with two exceptions. AbilityScore.status_display() and Chracter.status_screen() are both specific to this project. I could move them to another file, but as they currently stand, I am able to treat them as part of the object they belong to. They two methods are also right in my face if I make changes to the classes that should also reflect in their status displays.

As for the classes themselves, I will discuss a bit here. For consistency I will discuss them in the order they are listed in the file.

## AbilityScore

The system we are using for this game is called FluxRPG. It is my own system that I am currently developing. It is intended to work for both tabeltop and computer games.

There are nine ability scores. Each have a score and a modifier based on that score. The ``//`` operator in python makes generating the modifier very simple, since it is simply +1 for every five ranks in the score. Everything in the class is relatively simple and straight forward. I could make the class more complicated if I wanted, but there is no need to do so for this project.

## AbilityScore.__init__()

The initializer takes three values. **score** is the most important for reusability. **name** and **abbreviation** mostly exist for formatting purposes. By giving these nonsense default values, we can ignore the values, but we also don't crash things if we try to use them in real ways. This will simplify dropping the class unmodified into other projects.

**score** defaults to 10, because that is the default for the game system that we are using.


## Character

The **Character** class is effectively the character sheet for the character that is being looked at. For our purposes any Player, NPC, or monster encountered is a "Character." 

### Character.__init__()

Looking at the initialization function, you can see that everything is set to default values. This gives us quite a bit of flexibility for creating a new character or restoring an existing one. A dictionary of arguments, using the ``**`` operator gives us a clean and intuitive way to create easily readable templates.

By default, all ability scores start at 10. This is the "human norm" for ability scores in our setting.

**copper** represents how much money the character has. We will be representing the value as a mix of different types of coins in text, but in the background we will simply store it as the base unit, and then divide it appropriately for display and pricing purposes. If we were to create a more realistic game, we would handle this differently, but for a basic dungeon crawl, this is more than sufficient.

Again, **description** is specific to this project, though it may be useful in other projects as well.

## Derived Attributes

We have a number of methods that use the ability scores to build up derived attributes. These are things like max hitpoints and stamina.

Initially in the initializer, these are all set to their max values.

