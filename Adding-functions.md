You can actually add functions to Slang by editing the interpreter file and adding a tuple to the `functions` list.

This is what you would add to the list:

```py
("function_name", python_function, "description")
```

Everything with the above is self explanatory.

When writing your functions however, you should annotate the arguments to what they should be. Slang will use this to convert the arguments from a string to what it's supposed to be.

This is an example of how a function would look like:

```py
def print_x_10_times(x: str):
    for i in range(10):
        print(x)
```

Yeah, it's pretty simple.

(You actually reached the end of the wiki, btw)