An activity often conducted by analysts is to study the execution flow of a binary. Once some functions have been found, especially the entry points, it may be fruitful to find all functions called by it. This in turn allow to distinguish between code areas that are included in the program, but never called. For example, libraries are usually leveraged, but only certain functionalities are needed by the programmer, while some structures or utility functions are disregarded.

_Enoki_ allows the analyst to list all cross-references to and from a functions for analysis of the execution flow. This is done with the following functions:

- ```get_functions_called_by(_funcea)```; Retrieves the first level of functions called by the function at the specified address, i.e. this function is not recursive.

- ```get_all_sub_functions_called(_funcea)```; Returns a list of all functions called by the function at the specified address, as well as all subsequent functions called children function, i.e. this function is recursive and __can use quite an important amount of resources depending on the complexity of your file__.

- ```get_functions_leading_to(_funcea)```; Returns all the functions directly calling the function at the specified address. This function is not recursive.

## Listing Called Functions

Using the ```get_functions_called_by(_funcea)```, the analyst can determine what functions are directly called by a function, without extracting the entire sub-tree of calls. 

__Note:__ An IDA function object must be defined at the address specified, otherwise the function will fail.

```
Python>r = e.get_functions_called_by(0x5c2)
[*] 0x5d4: sub__003F0_PROGRAM_5C2 -> sub__02C00_PROGRAM_3C35.
Python>print(r)
[[1492, 15413, 'sub__02C00_PROGRAM_3C35']]
```

To retrieve the call tree from a root function, i.e. get all the function and sub-functions called, the analyst may want to use the ```get_all_sub_functions_called(_funcea)``` to get a matrix of all functions called. The matrix generated is similar to the result of the example above, other than it also include the depth of the call. For example:

```
Python>r = e.get_all_sub_functions_called(0x6DB6)
[*]0x6dd3: sub_6DB6 -> sub_6BA7.
[*] 0x6c1d: sub_6BA7 -> sub_2171.
[*] 0x6c46: sub_6BA7 -> sub_2171.
[*] 0x6c54: sub_6BA7 -> sub_2171.
[*]0x6df6: sub_6DB6 -> sub_6C8B.
[*] 0x6c99: sub_6C8B -> sub_20F0.
[*]  0x2101: sub_20F0 -> sub_2136.
...
print(r)
Python>[[28115, 27627, 'sub_6BA7', 0], [[27677, 8561, 'sub_2171', 1], [27718, 8561, 'sub_2171', 1], [27732, 8561, 'sub_2171', 1]], [28150, 27787, 'sub_6C8B', 0], [[27801, 8432, 'sub_20F0', 1], [[8449, 8502, 'sub_2136', 2]], ...]
```
In the example above, the last column of the matrix returned is the depth of the call within the call tree starting from a depth of 0. The first three elements are similar to the matrix returned by ```e.get_functions_called_by(_ea)```: [source_address, dest_address, name_of_dest_function, depth].

## Visual Tracing of the Tree

_Enoki_ also includes the ```color_all_functions_from(_funcea, _color)``` function to change the background color of all the call tree from a selected root function. It also returns the same matrix as the function ```get_all_sub_functions_called(_ea)```. Note that the ```color``` argument follows the _0xBBGGRR_ format. For example, to change the background of the functions to the color red:

```
Python>e.set_function_color(0x2C00, 0x0000FF)
```
You can also use some of the predefined colors in the _Enoki_ class:

```
Python>e.set_function_color(0x2C00, Enoki.RED)
Python>e.set_function_color(0x2C00, Enoki.YELLOW)
```

__Note:__ You may need to refresh the GUI by scrolling if the color does not immediately change.