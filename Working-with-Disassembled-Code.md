
The following functions in the _Enoki_ scripts are available to extract and search the disassembly:

-```get_disasm_between(_startea, _endea)```; returns a list of disassembled code between the two addresses provided.

-```get_function_disasm(_funcea)```; this function retrieves all of the disassembled and tokenized instructions of the function located at the specified address.

-```get_disasm_function_line(_funcea)```; returns a list of disassembled instructions in a single string from the function at the given address. See below for information about the difference with ```get_function_disasm(_funcea)```.

-```get_disasm_all_functions_from(_funcea)```; retrieves all the disassembled codes of the function at the specified address and all functions called from the function.

-```search_code_all_functions_from(_funcea, _search)```; This function searches all the disassembly of the function at the given address and all functions called from it for the specified regular expression.

## Getting the Code of a Function

It is often useful to study the code of a specific function to understand its purpose and provide additional insight on the bigger picture. _Enoki_ provides so base functions to manipulate the disassembled code. One of the first function is the ```get_disasm_between(_startea, _endea)``` which will return a list of all the disassembled instructions between two addresses. Each item in the list is a single string as displayed in the IDA GUI. Example:

```
Python>a = e.get_disasm_section(0x2C00, 0x2C10)
Python>a
['pop    ar0, 'sar     ar0, *', 'sar     ar1, *', 'lar     ar0, #106', ...]
```

The ```get_disasm_function_line(_funcea)``` function is a shortcut to retrieve the disassembled code of a function. instead of taking a starting and ending address, it simply takes an address within a function. This function is used by other function for searching specific strings.

```
Python>a = e.get_disasm_function(0x2CD0)
Python>a
['popd    *+', 'sar     ar0, *+', 'sar     ar1, *', ...]
```

Compare to the previous function, the ```get_function_disasm(_ea)``` returns a list of tokens rather than a single string, i.e. each instruction within the function is tokenized into strings and a list of these strings is returned:

```
...
0x2C00:	pop r1
0x2C01: load acc, 0
0x2C03: jmp 0x2C0A
...
s = get_function_disasm(0x2C00)
print(s)
[['pop', 'r1'], ['load', 'acc,', '0'], ['jmp', '0x2C0A']]
```

## Extracting the Code Tree

Building on the functions described in the previous section, _Enoki_ includes the ```get_disasm_all_functions_from(_funcea)```, which will return an array of all the disassembled code within the function at the specified address, and also of all functions called from this function and further down the call tree. This function is recursive and __may use large amount of resources based on the complexity of your file.__

```
Python>a = e.get_disasm_all_functions_from(0x2C00)
Python>print(a)
{'sub_2C00': ['popd    *+', 'sar     ar0, *+', 'sar     ar1, ...],
 ...
 'sub_23CC': ['popd    *+', 'sar     ar0, *+', 'sar     ar1, ...] }
```

The function returns a dictionary in which the key is the function and value is an array of string containing the disassembled code of the function. This function can be useful to focus efforts on code that is actually used within the binary and ignore the functions left uncalled. 

## Searching the Disassembly

Using the ```get_disasm_all_functions_from(_funcea)```, a search function is also included called ```search_code_all_functions_from(_funcea, _search)``` which allow an analyst to search all the disassembled code reachable from the function at the specified address. 

```
Python>a = e.search_code_all_functions_from(0x0800, "1EFh")
Python>print(a)
[('sub_0800', 'lacc #1EFh, *+'), ('sub_0800', 'lacc #1EFh, *+')]
```
In the example above, two __LACC__ instructions containing the "1EFh" is found in the same function, hence it appears twice in the results. Multiple instructions can be searched using the _OR_ operation, i.e. the _|_ character.
