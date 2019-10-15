Intuition and Plans
=========

Description
-----
In this wiki, I will walk-through my research and reasons behind why I chose to implement the program a certain way. This wiki will serve as a memo that I can use to refresh myself and it should also serve as a guide for other developers to catch up in case they want to customize the program.

Brute Force
-----
We can choose to approach the map generator problem the easy way: brute-force randomly generate maps and check to see if the maps satisfy our constraints, keep the ones that do and discard others. Assuming our algorithm on takes in 3 parameters (Width, Height, and Colors), the time complexity would be ```d ^ n```, where ```d = number of colors``` and ```n = width x height```. Therefore the time complexity would quickly grow as map size grows (i.e. increase in width and height). 

My approach
-----
So my first intuition to approach this problem is to generate maps by satisfying each color/constraint after one another in rounds. For each round we solve one constraint, after each round our search space will be reduced, hence our run-time will be greatly reduced. Here's a pseudocode of my algorithm, it will be easier to understand:

```python
current_maps = [blank_map]
new_maps = []
for constraint in constraints_list:
  # generate new maps based on current maps that satisfy previous constraint
  new_maps = build_base_on_constraint(current_maps, constraint)
  # New maps becomes current maps for next iteration (constraint)
  current_maps = new_maps

return current_maps
```

```build_base_on_constraint()``` will be built as follow:

```python
def build_base_on_constraint(input_maps, constraint):
  new_maps_all = []
  for map in input_maps:
    # Get available shapes in current map to see which shape(s) can satisfy the constraint
    shapes = identify_available_shapes(map)
    new_maps = generate_new_maps(map, shapes, constraint)
    new_maps_all.append(new_maps)

  return new_maps_all
```

```identify_available_shapes()``` will be implemented using [the following method detailed on StackOverflow discussion](https://stackoverflow.com/a/17902398).

TODO:
-----
```generate_new_maps()``` still need to be laid out and detailed. Time-complexity of my approach still need to be analyzed.

