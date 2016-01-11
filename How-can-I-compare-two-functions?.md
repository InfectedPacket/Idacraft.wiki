## Usage

In some cases, you may want to find functions that are similar to each other or nearly similar. For example, [_Accessor_ and _Mutator_](http://classes.mst.edu/compsci1570/mutators.htm) functions often only differ by the memory address they are fetching. Therefore, comparing all functions to typical _mutator_ functions can provide better understanding of the code.

You can do this with the _Enoki_ script by using the ```compare_functions``` function. This function takes 2 arguments:

1. An address located in the first function to compare and;
2. An address located in the second function to compare.

The function will attempt to retrieve the function objects located at the address provided. As such, you must have defined the function in IDA prior to using the ```compare_functions``` function. _Enoki_ will then compare the instructions of both functions and determine their similarity. The comparison is done using the [difflib.SequenceMatcher](https://docs.python.org/2/library/difflib.html) class of the _difflib_ module. The algorithm used in a modified version of the [_Gestalt pattern matching_](http://collaboration.cmc.ec.gc.ca/science/rpn/biblio/ddj/Website/articles/DDJ/1988/8807/8807c/8807c.htm), developed by Ratcliff and Obershelp in the 80s. The ```compare_functions``` will return a value between 0 and 1, indicating the degree of similarity between instructions from both function, 0 indicating completely difference functions while a value of 1.0 points to identical instructions.

__Note: ```compare_functions``` compares only the instructions of the functions, not the operands.__

## Example

```
f1_ea = 0x2C00
f2_ea = 0x0800
f1_name = GetFunctionName(f1_ea)
f2_name = GetFunctionName(f2_ea)
s = e.compare_functions(f1_ea, f2_ea)
print("[*] Similarity between {:s} and {:s}: {:f}".format(f1_name, f2_name, s))
```

## References

-John W. Ratcliff, David E. Metzener, Pattern Matching Approach: the Gestalt Approach, [http://collaboration.cmc.ec.gc.ca/science/rpn/biblio/ddj/Website/articles/DDJ/1988/8807/8807c/8807c.htm](http://collaboration.cmc.ec.gc.ca/science/rpn/biblio/ddj/Website/articles/DDJ/1988/8807/8807c/8807c.htm)

-Hex-Rays, GetFunctionName(ea), [https://www.hex-rays.com/products/ida/support/idapython_docs/idc-module.html#GetFunctionName](https://www.hex-rays.com/products/ida/support/idapython_docs/idc-module.html#GetFunctionName)

