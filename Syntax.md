The syntax for Slang is the result of me picking the easiest route to implement on every turn.

Here's what a hello world program looks like:

```sponge
print "Hello, world!"
```

Yuck! And that's not the worst example:

```sponge
var int x 3
```

That's a variable.

The worst example I can think of:

```sponge
var fun out add 1 1
```

That's the equivalent of `out = 1 + 1`. That's not a function! I don't know why I made it like that.

# Variables

The yummy sweet syntax for variables:

```
var [type] [name] [value]
```

[type] is one of four values: `int`, `float`, `str`, or `fun`.

Everything is self explanatory except for `fun`, that's actually the output of a function, not you defining a function.

For example, to define a string variable with the name `hp` and the value `"Hello, people!"`, you'd do this:

```sponge
var str hp "Hello, people!"
```

To define a variable named `sinout` with whatever the output of the function `sin` outputs with the argument `99`:

```sponge
var fun sinout sin 99
```

It's simple now, no?

Now to access variables...

If you wanna for example print `hp` now, you'd do this:

```sponge
print $hp
```

It's like PHP. (i think that's how you access vars in php idk im horrible at writing this)

# Comments

It's a line starting with `# ` (yes, you need a space after it).

<details>
    <summary>Wanna know something ridiculous?</summary>
    Comments are functions! Why the fuck did I do that!
</details>


# Anything else

Slang uses functions for everything. Did you know that defining variables is a fucking function???

You just put the function name, a space, then all the arguments after separated by space.

Slang actually silently converts arguments to what the functions say they're supposed to be (or it defaults to strings).

If you want to give a string argument to a Slang function, you just type it in no quotes. But if it has spaces inside it, that's when you need quotes. You can use double quotes or single quotes.

You can also escape quote characters in strings with a backslash. You escape backslashes with a backslash. Standard stuff.

(You actually reached the end of the wiki, btw)

Also make sure to run `py main.py help` for a list of functions and their descriptions. Provide an extra argument to see the description for the specific function.