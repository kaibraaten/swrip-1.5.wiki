The Imp mudprog library is a collection of functions that are similar to the ifchecks you're
used to from mud progs. It's fully implemented in Impscript and you can find it in the ``data/scripts/mudprog.py``
file.

Since Imp, like Python, uses dynamic typing some functions will accept multiple types as parameters. This also means that some functions can be joined together because they're identical except the types the operate on. For instance, ``otypeinobj()``, ``otypecarry()``, and ``otyperoom()`` do the same thing only on different lists of objects, so they have been replaced with ``otypeincontainer()``.

The code is documented with comments above the functions, so I won't repeat any of that here, instead I urge you to look at the script if you want to use these functions.
