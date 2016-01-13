One of the first action taken by any analyst on a known or unknown file is usually to extract the strings from the file to have an idea of what is going on in it. _Enoki_ provides a few functions to gather information from strings object in a binary, either for extracting or creating [_StringItem_](https://www.hex-rays.com/products/ida/support/idapython_docs/idautils.Strings.StringItem-class.html) objects. 

## Extracting Strings

To extract the strings currently detected in IDA, the analyst can use on of these functions:

-```get_string_at(ea)```; retrieves a null-terminated strings at the given position if any present;

-```get_all_strings(_filter, _encoding)```; retrieves all _StringItem_ objects matching the filter and given encoding within the file;

-```show_all_strings```; Prints all strings found with their addresses in the interpreter and returns an array of strings.

### Creating a _StringItem_

#### Example

In this example, we have located a string at ```0x1BADD```. To be able to use it in our scripts, it would be best to tell IDA that the bytes at this location are actually a string, so the proper _StringItem_ object be created. We can do so via the user interface, by right-clicking on the first letter and selecting the string in the context menu. We could also just press __A__ and the string can be created. Using the _Enoki_ script, you can use the following command:

```
Python>e.create_string_at(0x1BADD)
1
```

If the _StringItem_ object was created successfully, the function returns 1, or _Enoki.SUCCESS_.

### Retrieving a Single String

To extract a single string at a specific address, simply call the ```get_string_at(ea)```, where ```ea``` is the address of the function. If the given address is valid, _Enoki_ will try to get the type of string at the address, i.e. ASCII or Unicode, and return the _StringItem_ object found at this location, if any.

__Note__: In many case, you will need to have a _StringItem_ created at the address before using this function, otherwise you may receive the following exception:

```TypeError: in method 'get_max_ascii_length', argument 2 of type 'int32```

Consult the previous section to create a _StringItem_ using _Enoki_.

#### Example

Following the example defined in the previous section, we can use the ```get_string_at(ea)``` to retrieve the newly created _StringItem_ at 0x1BADD:

```
Python>e.get_string_at(0x1BADD)
Copyright (c) 1996
```

### Listing all Strings

_Enoki_ provides 2 functions to get all the strings defined:

-```get_all_strings(_filter, _encoding)```; retrieves all _StringItem_ objects matching the filter and given encoding within the file;

-```show_all_strings(_filter, _encoding)```; Prints all strings found with their addresses in the interpreter and returns an array of strings.

####Example

```
Python>e.show_all_strings(_filter="Copy")
[>]	0xb83b: Multitasking Operating System -- Copyright 1990
[>]	0x1badd: Copyright (c) 1996
```

__Note__: If _StringItem_ have not been defined explicitly for the strings, it may not be appear in the results. The analyst must there create the string manually as demonstrated in the first section. 

### Finding Strings

In some cases, IDA will no identify the strings automatically, either because there are no processor defined or the underlying system is using a different terminator character for example. To find strings, the analyst can leverage the ```find_byte_string(_startea, _endea, _bytestr)``` function combined with words or character sequences expected to be found in the file. For example, the word _Copyright_ may often appear. Using the _ASCII_ or _UNICODE_ encoding of the string, we can leverage the function as per example below:

```
Python>byte_s = ["{:x}".format(ord(c)) for c in "Copyright"]
Python>print(byte_s)
['43', '6f', '70', '79', '72', '69', '67', '68', '74']
Python>byte_str = ' '.join(byte_s)
Python>r = e.find_byte_string(MinEA(), MaxEA(), byte_str)
Python>[hex(i) for i in r]
['0xb86a', '0x1badd']
```

From there, you can use the ```create_string_at(_ea)``` function to create the _StringItem_ objects.

