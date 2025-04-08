[Top](./)

# class Game

Look at [src/game.py](https://github.com/cagox/quest/blob/main/src/game.py) for the source code.

**Game** is where the main game loop will live. It will pull in the various elements to make the game operate.

This is my current focus of effort, at least until I have the basic parser built up enough to let the player move around and look at rooms.

As such, this document will currently hold notes on what I plan to do next.

## class Game Road Map

1. ~~Change initializer to take the **world** object as one of its arguments.~~
2. ~~create class **Interpreter**~~
3. ~~Add stop(message) method to **World**~~
4. ~~Add exit commands to parser.~~
5. ~~Add Character.say()~~
6. ~~Implement looking.~~
    - ~~Add exits and contents to Room.status() (renamed to Room.look())~~
    - ~~Implement looking at exits.~~
7. ~~Implement movement.~~



## class Interpreter

The interpreter will take a **Game** object as one of its arguments, so that it can get all of the rest of the settings from there as needed.

**Game** holds a reference to the world, and to the player, and the player holds a reference to their current location. This will let the parser access everything it needs in order to manipulate the world.

It will look roughly something like this:

```python
class Interpreter:
    def __init__(self, game):
        self.game = game;

    def eval(self, command):
        tokens = command.split() #Tokenize
        self.parse(tokens)

    def parser(self, tokens):
        verb = tokens[0]
        if verb == "!exit" or verb == ":q":
            game.stop(f"Good Bye! Inovked by {tokens[0]}")
        if verb[0] == '"':
            message = " ".join(tokens) 
            message = message.strip('"')
            game.player.say(message)
            return
        if verb == "say":
            message = " ".join(tokens[1:])
            message = message.strip('"')
            game.player.say(message)
            return
```




