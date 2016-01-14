An activity often conducted by analysts is to study the execution flow of a binary. Once some functions have been found, especially the entry points, it may be fruitful to find all functions called by it. This in turn allow to distinguish between code areas that are included in the program, but never called. For example, libraries are usually leveraged, but only certain functionalities are needed by the programmer, while some structures or utility functions are disregarded.

_Enoki_ allows the analyst to list all cross-references to and from a functions for analysis of the execution flow. This is done with the following functions:

- ```get_functions_called_by(_funcea)```; Retrieves the first level of functions called by the function at the specified address, i.e. this function is not recursive.

- ```get_all_sub_functions_called(_funcea)```; Returns a list of all functions called by the function at the specified address, as well as all subsequent functions called children function, i.e. this function is recursive and __can use quite an important amount of resources depending on the complexity of your file__.

- ```get_functions_leading_to(_funcea)```; Returns all the functions directly calling the function at the specified address. This function is not recursive.

## Listing Called Functions

Using the ```get_functions_called_by(_funcea)```, the analyst can determine what functions are directly called by a function, without extracting the entire sub-tree of calls. 

__Note:__ An IDA function object must be defined at the address specified, otherwise the function will fail.

```
Python>e.get_functions_called_by(0x5c2)
[*] 0x5d4: sub__003F0_PROGRAM_5C2 -> sub__02C00_PROGRAM_3C35.
[[1492, 15413, 'sub__02C00_PROGRAM_3C35']]
```

To be continued..