**The old Mudprog language has been superseded by a [[proper programming language|Impscript]]. This page remains here because Mudprogs are still supported so that old existing scripts continue working. But do yourself a favor and stick to [[Impscript]] going forward.**

This version of SWRiP has some extensions to the mudprog scripting language. Everything you need to know is documented here. It's fully backwards compatible, meaning all existing scripts will behave like before. There's no option to disable the extensions, because there wouldn't be any point to that.

# if position($*) == \<text string\>

This ifcheck now also works with text strings like "sitting" in addition to numbers as before.

# if sex($*) == \<text string\>

This ifcheck now also works with text strings like "male", "female" and "neutral" in addition to numbers as before. Note that "neutral" and "undistinguished" are considered the same, so make your pick.

# if knowsskill($*) == \<skill name\>

Checks whether a character knows a certain skill. Knowing a skill is defined as having 1 or higher in that skill.

# Negation operator

This is a highly useful addition. It allows you to do things like ``if not isjedi($*)``. Note that it generally only works on ifchecks that are predicates, that is, ifchecks that only deal with true or false. So ``if not ovnuminv(123) < 1`` won't work. I just don't see the point of supporting that since you can write the negation directly like this: ``if ovnuminv(123) >= 1``. Nothing bad happens if you tack on the ``not`` operator, but it won't do anything.

# if ovnuminobj(\<vnum\>) \<operator\> \<number\>

This is an enhancement to make object progs more powerful. This check only works with object progs. It allows you to find out how many items with a specific vnum are inside a container. The script must be placed on the container.

# if otypeinobj(\<object type\>) \<operator\> \<number\>

This is an enhancement to make object progs more powerful. This check only works with object progs. It allows you to find out how many items of a certain type are inside a container. The script must be placed on the container.

# opoload

This is the same as ``mpoload``, except that you'd call it in an object prog, and the loaded object will be put inside the object that has the prog.
