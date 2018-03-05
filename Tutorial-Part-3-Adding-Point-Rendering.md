Now we're going to edit BoardRenderer to render the settlements and cities between hexes.
First, let's change the test method:

```python
if __name__ == "__main__":
    g = Game()
    br = BoardRenderer(g.board, [50, 10])
    # Add some settlements
    g.add_settlement(player=0, r=0, i=0, is_starting=True)
    g.add_settlement(player=1, r=2, i=3, is_starting=True)
    g.add_settlement(player=2, r=4, i=1, is_starting=True)
    # Add some roads
    g.add_road(player=0, start=[0, 0], end=[0, 1], is_starting=True)
    g.add_road(player=1, start=[2, 3], end=[1, 2], is_starting=True)
    g.add_road(player=2, start=[4, 1], end=[4, 2], is_starting=True)
    br.render()
```

Make sure it runs and then we'll make the settlements render.
First, let's add different colors for the players. Add this to `__init__`.

```python
# Different colors to use for the 4 players
self.player_colors = [
    self.terminal.red,
    self.terminal.blue,
    self.terminal.green,
    self.terminal.yellow
]
```

Great. When there's a settlement on a hex, it should look like this:

```
 ___
/H N\
\.__/
```

Now let's make the board render points after it renders the hexes.

```python
# Get the x, y coordinates for a point from a row and index
def get_point_coords(self, row, index):
    # Initial coords
    x = 1
    y = 0
    # Each row moves the point down
    # Do different positioning if the row is in the top/bottom half of the board
    half_length = math.floor(len(self.board.points) / 2)
    if row < half_length:
        # Each index moves the point over two
        x += 2 * index
        # Each second index moves the point down one
        y += 1 * math.floor(index / 2)
        # Each row moves the point down and to the left
        x -= 4 * row
        y += 1 * row
    # If the row is in the bottom half, the point should be moved down and to the right
    if row >= half_length:
        diff = row - half_length
        # Move the point to the first position in the bottom row
        x -= 4 * half_length - 2
        y += half_length
        # Move down for each row
        y += 2 * diff
        # Move down and to the right for each index
        y += math.ceil(index / 2)
        x += 2 * index
    # Return point
    return [x, y]
```

Now let's add `render_point`:

```python
# Draw a point on the hex
def render_point(self, point_obj):
    # Get the building
    building = point_obj.building
    # Check it exists
    if building != None:
        # Check the point's coordinates
        coords = self.get_point_coords(point_obj.position[0], point_obj.position[1])
        # Draw a dot there
        position = self.terminal.move(self.center[1] + coords[1], self.center[0] + coords[0])
        print(position + ".")
```

Finally, let's add this to `render`:

```python
def render(self):
    # Clear screen
    print(self.terminal.clear())
    # Render hexes
    for r in self.board.hexes:
        for h in r:
            self.render_hex(h)
    # Render points
    for r in self.board.points:
        for p in r:
            self.render_point(p)
```

Run the code and you should see something like:

```
           ___
       ___/P 8\___
   ___/F 3\___/D  \___
  /M12\___/P 3\___/W 9\
  \___/W 5\___/H 4\___/
  /W11\___/F10\___/M 9\
  \__./H10\___/H 4\___/
  /P11\___/F 5\___/F 6\
  \___/W 2\___/P 8\___/
      \___/M 6\___/
	  \___/
```

Sweet, we now have points. Let's add colors.

```python
# Get the owner of the point
owner = building.owner
print(self.player_colors[owner] + position + "." + self.terminal.normal)
```

And there we go. You should now see colored points on your board where there are settlements.
Let's quickly add road rendering, as it will mostly piggyback off of point rendering.

```python
# Render a road onto the board
def render_road(self, road_obj):
    # Position to draw the road
    pos = [0, 0]
    # String to draw representing the road
    # Should be either "\", "/" or "___"
    road_str = ""
    # Get the points
    point_one_pos = road_obj.point_one
    point_two_pos = road_obj.point_two
    # Get their coordinates
    p_one_coords = self.get_point_coords(point_one_pos[0], point_one_pos[1])
    p_two_coords = self.get_point_coords(point_two_pos[0], point_two_pos[1])
    # If they're on the same line
    if p_one_coords[1] == p_two_coords[1]:
        # Just draw a line between them
        pos = [min(p_one_coords[0], p_two_coords[0]), p_one_coords[1]]
        road_str = "___"
    else:
        if p_one_coords[0] < p_two_coords[0]:
            if p_one_coords[1] < p_two_coords[1]:
                road_str = "\\"
            else:
                road_str = "/"
        else:
            if p_one_coords[1] < p_two_coords[1]:
                road_str = "/"
            else:
                road_str = "\\"
        pos = [min(p_one_coords[0], p_two_coords[0]) + 1, max(p_two_coords[1], p_one_coords[1])]

    # Get position
    render_pos = self.terminal.move(pos[1] + self.center[1], pos[0] + self.center[0])
    # Print the road
    print(self.player_colors[road_obj.owner] + render_pos + road_str)
``` 

And there we go. Colored roads should now appear on your board! Congrats!
