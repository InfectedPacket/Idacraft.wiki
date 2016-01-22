While reverse engineering a specific file, a time will come when the analyst seeks to understand the purposes of the different code segments included. For instance, the analyst may want to find the TCP/IP stack, or memory allocation and management. These functions often contains specific values, instructions sought to allow identification of the code analyzed.

## Searching in Functions

In many cases, the analyst is looking for specific instructions, whether to look for a functionality, arguments or indicators of weaknesses in the code. _Enoki_ provides some functions to do so. One of the most basic one is the ```function_find_all(_funcea, _criteria)```, which allows the user to match instructions within a specific function to a list of regular expressions.

```
sub_A8BF:
0A8BF: popd *+
0A8C0: lar   ar0, *+
0A8C1: lar   ar1, *+
0A8C2: sar   ar0, *+
0A8C3: ldp   #15Ah
... 

Python>r = e.function_find_all(0xA8BF, ["popd", "#15Ah"])
Python>print(r)
['popd    *+              ; Pop Top of Stack', 
 'ldp     #15Ah           ']
```

In the example above, ```function_find_all``` will first get the function at address 0xA8BF. If no function are defined there, an empty list is returned. Otherwise, for each disassembled instruction in the function, it will attempt to match one of the regular expression provided using the ```re.search`` function of the ```re``` module. If a match is found, it stores the instruction found into a list, which is returned once all regular expressions have been tested on each instruction of the function. This function acts slightly like the _intersection_ operation.

In some cases, the analyst may seek functions that contains _ALL_ of the provided regular expressions. Thus _Enoki_ includes the ```function_contains_all(self, _funcea, _criteria)``` function. Similarly to ```function_find_all```, it takes the address of a function and a list of regular expressions, but will seek an instructions that matches _ALL_ of the regular expressions provided. The functions returns _True_ if all of the regular expressions were matched.

```
popd    *+
sar     ar0, *+
sar     ar1, *
sar     ar0, #1
lar     ar0, *0+, ar2 ;(dseg:0001)
...
	
Python>e.function_contains_all(0xBFDC, ["popd", "lar\\s+ar"])
True
Python>e.function_contains_all(0xBFDC, ["popd", "lar\\s+ar7"])
False	
```

__Note:__ This function does not return the matched instructions, only __True__ or __False__. 

## Searching in Many Functions

Of course, in most cases, the analyst is seeking to locate functions containing specific code, either to locate calls to unsafe functions or to find inputs and outputs. _Enoki_ builds on the functions described in the previous section and provides the following:

-```find_all_functions_contain(_criteria, _startea=MinEA(), _endea=MaxEA())```; search all functions between the provided boundaries for the ones containing _ALL_ of the matching regular expressions. See ```function_contains_all``` for additional details.

-```search_code_all_functions_from(_funcea, _search)```; searches all the disassembled code reachable from the function at the specified address for the given regular expression.

### Examples

Below is an example usage of the ```find_all_functions_contain``` function. The first call looks between addresses 08F59 and 09000 for functions that contains the __POPD__ and __LAR AR__ instructions, and returns a list of functions containing instructios matching both expressions. In the second use, the script looks between addresses 08F59 and 09000 for functions that contains the __POPD__ and __LAR AR7__ instructions. In this case, no results are found.

```
Python>e.find_all_functions_contain(["popd", "lar\\s+ar"], _startea=0x8F59, _endea=0x9000)
['sub_8F42', 'sub_8F97', 'sub_8FE8', ...]

Python>e.find_all_functions_contain(["popd", "lar\\s+ar7"], _startea=0x8000, _endea=0x8FFF)
[]
```

The second example demonstrate the use of the ```search_code_all_functions_from``` function, which looks for functions containing instructions matching the given regular expression. It however limits the search to function accessible from the function at the given address.

```
Python>a = e.search_code_all_functions_from(0x0800, "1EFh")
Python>print(a)
[('sub_0800', 'lacc #1EFh, *+'), ('sub_0800', 'lacc #1EFh, *+')]
```

As shown above, the function will return a list of tuple, each containing the name of the function the matching instruction was found, along with the matching instruction. __Note:__ if the same instruction appears more then once, it will be included in the results as many times it appears in the function.

### Finding Instructions

Additional functions are included to analyze the disassembly. Two of them are ```get_closest_previous_instr( _ea, _instruction, _max=20)``` and ```get_closest_next_instr(_ea, _instruction)```. Both of these functions allow the analyst to search the closest matching instruction from a specific address. For example, a user may be interested in knowing the next closest __CALL__ or __JMP__ instructions.

```
Example:
 0x2C00 lacl  #FFh
 0x2C01 sacl  *+
 0x2C02 sbrk  #5
 0x2C03 lar   ar1, *- 
 0x2C04 call SUB_02CC4
...
Python>e.get_closest_previous_instr(0x2C01, "call")
(11268, 'call SUB_02CC4')
```

As shown above, both functions will return a tuple containing the address of the matching instruction and the disassembled instruction. The analyst can also defined a range in number of instructions to limit the search using the ```_max``` argument, which is set to 20 per default. Using the example above, we can limit the search to 5 instructions following 0x2C01:

```
Python>e.get_closest_previous_instr(0x2C01, "call", _max=5)
(11268, 'call SUB_02CC4')
```
