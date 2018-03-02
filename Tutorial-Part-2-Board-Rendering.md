# Tutorial

## Part 2: Rendering the board

We are going to render the gameboard in ascii in this tutorial. We'll be using the [blessings](https://pypi.python.org/pypi/blessings/) library.

First, let's add some skeleton code for BoardRenderer

`board_renderer.py`
```python
from pycatan.board import Board
from pycatan.game import Game
from blessings import Terminal

class BoardRenderer:
    # Store board to draw when render is called
    def __init__(self, board):
        pass
    # Draw a single hex of the board
    def render_hex(self, hex_obj):
        pass
    # Draw the entire board
    def render(self):
        pass
```

Now that we have some structure, let's write a short test at the end of the file so we can see what BoardRenderer will draw.

```python
if __name__ == "__main__":
    g = Game()
    br = BoardRenderer(g.board)
    br.render()
```

Now let's make `render_hex` just draw the `position` attribute of each hex

```python
    def render_hex(self, hex_obj):
        print(hex_obj.position)
    # Draw the entire board
    def render(self):
        for r in self.board.hexes:
            for h in r:
                self.render_hex(h)
```
Running the program should now give:
```
Printing hex at [0, 0]
Printing hex at [0, 1]
Printing hex at [0, 2]
Printing hex at [1, 0]
Printing hex at [1, 1]
Printing hex at [1, 2]
Printing hex at [1, 3]
Printing hex at [2, 0]
Printing hex at [2, 1]
Printing hex at [2, 2]
Printing hex at [2, 3]
Printing hex at [2, 4]
Printing hex at [3, 0]
Printing hex at [3, 1]
Printing hex at [3, 2]
Printing hex at [3, 3]
Printing hex at [4, 0]
Printing hex at [4, 1]
Printing hex at [4, 2]
```

Great. Now let's make `render_hex` actually draw a hex.
Our hexes are going to look like this:
```
 ___
/ H \
\___/
```

So let's implement `render_hex`

```python
def render_hex(self, hex_obj):
    # the lines needed to draw each hex
    hex_lines = [
        " ___ ",
        "/ h \\",
        "\\___/"
    ]
    # draw the lins
    for line in hex_lines:
        print(line)
```

Now our output should look like this:

```
 ___
/ H \
\___/
 ___
/ H \
\___/
```

Better, but we still don't know what kind of hex it is. So let's add

```python
from pycatan.hex_type import HexType
```

to the top and then add a new method.

```python
# Get a 1 letter long string representation on a certain hex type
@staticmethod
def get_hex_type_string(hex_type):
    if hex_type == HexType.HILLS:
        return "H"
    elif hex_type == HexType.MOUNTAINS:
        return "M"
    elif hex_type == HexType.PASTURE:
        return "P"
    elif hex_type == HexType.FOREST:
        return "F"
    elif hex_type == HexType.FIELDS:
        # Since F is already used, use W for "wheat"
        return "W"
    elif hex_type == HexType.DESERT:
        return "D"
    else:
        raise Exception("Unknown HexType %s passed to get_hex_type_string" % hex_type)
```

Now we can add this method to `render_hex`

```python
def render_hex(self, hex_obj):
    # the lines needed to draw each hex
    hex_lines = [
        " ___ ",
        "/ %s \\" % BoardRenderer.get_hex_type_string(hex_obj.type),
        "\\___/"
    ]
    # draw the lines
    for line in hex_lines:
        print(line)
```

Perfect. Now when we run it, we should get something like this:

```
 ___
/ D \
\___/
 ___
/ F \
\___/
 ___
/ M \
\___/
```

Finally, let's make them intersecting nicely. Here's an example board:

```
     ___
 ___/ D \___
/ F \___/ H \
\___/ P \___/
/ M \___/ F \
\___/W 2\___/
    \___/
```
In PyCatan, hexes are stored a `row, index`. The above board would be stored as:

row | index | Hex
----|-------|----
 0  |   0   |  D
 0  |   1   |  H
 1  |   0   |  F
 1  |   1   |  P
 1  |   2   |  F
 2  |   0   |  M
 2  |   1   |  W

So let's make a method to get the `x, y` coordinate from a `row, index`.

```python
# Get the x, y coordinates for a hex from a row and index
def get_render_coords(self, row, index):
    # Initial coords
    x = 0
    y = 0
    # Width/Height of each hex
    # Each row is further left than the previous, so decrease x based on row
    x -= 4 * row
    # Each row is also half a hex further down than the previous one
    y += 1 * row
    # Each index moves the hex down and to the right half a hex each
    x += 4 * index
    y += 1 * index
    # If the row is in the bottom half, it should move the hex down and to the left
    length = len(self.board.hexes)
    # Return coords
    return [x, y]
```

Now let's use that in `render_hex`.
```python
def render_hex(self, hex_obj):
    # the lines needed to draw each hex
    hex_lines = [
        "___",
        "/ %s \\" % BoardRenderer.get_hex_type_string(hex_obj.type),
        "\\___/"
    ]
    # Get the x, y coordinates to render the hex
    coords = self.get_render_coords(hex_obj.position[0], hex_obj.position[1])
    # The center of the board
    center = [50, 10]
    # Draw each hex's lines
    for line_index in range(len(hex_lines)):
        # Shift the first line over by 1
        x_offset = 1 if line_index == 0 else 0
        # Get position
        position = self.terminal.move(center[1] + line_index + coords[1], x_offset + center[0] + coords[0])
        # Print the line
        print(position + hex_lines[line_index])
```

Now let's run it and see what happens.

```
                   ___
               ___/ P \___
           ___/ D \___/ F \___
       ___/ H \___/ M \___/ P \
   ___/ W \___/ M \___/ M \___/
  / F \___/ H \___/ W \___/ P \
  \___/ W \___/ P \___/ F \___/
      \___/ H \___/ F \___/ W \
          \___/   \___/   \___/
```

Uh oh, that's not what we were hoping expecting. The problem is that the bottom half of the hexes have to be shifted down their row, so that they make a hexagonal shape.
Add this to `get_render_coords` right before the `return` statement:

```python
# If the row is in the bottom half, it should move the hex down and to the left
length = len(self.board.hexes)
if row > length / 2:
    # Move if one hex to the right for every row between its row and the halfway row
    x += 4 * math.ceil(row - length / 2)
    # Move it one hex down for every row between its row and the halfway row
    y += 1 + math.floor(row - length / 2)
```

Now run it and:

```
           ___
       ___/ F \___
   ___/ P \___/ H \___
  / W \___/ F \___/ W \
  \___/ P \___/ P \___/
  / M \___/ M \___/ W \
  \___/ M \___/ W \___/
  / F \___/ F \___/ H \
  \___/ D \___/ H \___/
      \___/ P \___/
          \___/
```

Success! Now all we need is to add the numbered tokens, which are accessible at `Hex.token_num`.
In `render_hex`:

```python
# the lines needed to draw each hex
hex_lines = [
    "___",
    "/%s%s\\" % (BoardRenderer.get_hex_type_string(hex_obj.type), str(hex_obj.token_num).rjust(2) if hex_obj.token_num else "  "),
    "\\___/"
]
```

```
           ___
       ___/D  \___
   ___/W 9\___/F 5\___
  /W 6\___/F 4\___/F 8\
  \___/M 9\___/P10\___/
  /F12\___/P 3\___/H 3\
  \___/W 6\___/M 2\___/
  /P 4\___/H 8\___/P11\
  \___/M11\___/H 5\___/
      \___/W10\___/
          \___/
```

Congrats, we've got out board rendering! In the next part we'll make settlements and cities render too.
