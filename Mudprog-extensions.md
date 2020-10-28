**The old Mudprog language has been superseded by a [[proper programming language|Impscript]]. This page remains here because Mudprogs are still supported so that old existing scripts continue working. But do yourself a favor and stick to [[Impscript]] going forward.**

This version of SWRiP has some extensions to the mudprog scripting language. Everything you need to know is documented here. It's fully backwards compatible, meaning all existing scripts will behave like before. There's no option to disable the extensions, because there wouldn't be any point to that.

First let me ask a question. Which of the following snippets would you prefer?


    if isimmort($n)
        if level($n) > 10
            if race($n) != wookiee
              something
            endif
        endif
    else
        if class($n) == combat
            somethingelse
        else
            if foo($n)
              or bar($n)
                yetsomethingelse
            endif
        endif
    endif

Or...

    if isimmort($n)
      and level($n) > 10
      and race($n) != wookiee
        something
    elif class($n) == combat
        somethingelse
    elif foo($n)
      or bar($n)
        yetsomethingelse
    endif

I'm confident just about everyone would agree the second snippet is nicer. It's much easier to follow the logic. **Update: The two snippets above are NOT equivalent. My bad. if-and does not work correctly. Check back later.**

Generally speaking these enhancements are implemented without altering the original script driver engine. This is because it would be very risky. Instead new features are translated into old ones before the script is fed into the driver. In the above example, the second snippet is rewritten into the first one.

# if-elif-else

In the original mudprog language there's no concept of "else if". You don't strictly need it of course, but not having it can make the code hard to read as in the example at the top of the page. In our extended language we introduce ``elif``. Looking at the example at the top should make it obvious how it works.

# ~~if-and~~

**This extension is currently not working correctly.**

~~The original language has `if-or` but not `if-and`. See the example at the top to discover how `if-and` can improve your life.~~

~~*Caution: In a real programming language you can mix ``and``/``or`` in the same expression. Don't do this in mudprogs, it's not supported.*~~

# Comments
Any line beginning with ``--`` is considered a comment.

Example:

    -- I'm a comment
    mpecho Some clever echo.

Note that you can't tack a comment to the end of another statement. Comments must be on its own line.

# if position($*) == \<text string\>

This ifcheck now also works with text strings like "sitting" in addition to numbers as before.

# if sex($*) == \<text string\>

This ifcheck now also works with text strings like "male", "female" and "neutral" in addition to numbers as before. Note that "neutral" and "undistinguished" are considered the same, so make your pick.

# if knowsskill($*) == \<skill name\>

Checks whether a character knows a certain skill. Knowing a skill is defined as having 1 or higher in that skill.

# Negation operator

This is a highly useful addition. It allows you to do things like ``if not isjedi($*)``. Note that it generally only works on ifchecks that are predicates, that is, ifchecks that only deal with true or false. So ``if ovnuminv(123) < 1`` won't work. I just don't see the point of supporting that since you can write the negation directly like this: ``if ovnuminv(123) >= 1``. Nothing bad happens if you tack on the ``not`` operator, but it won't do anything.

# if ovnuminobj(\<vnum\>) \<operator\> \<number\>

This is an enhancement to make object progs more powerful. This check only works with object progs. It allows you to find out how many items with a specific vnum are inside a container. The script must be placed on the container.

# if otypeinobj(\<object type\>) \<operator\> \<number\>

This is an enhancement to make object progs more powerful. This check only works with object progs. It allows you to find out how many items of a certain type are inside a container. The script must be placed on the container.

# opoload

This is the same as ``mpoload``, except that you'd call it in an object prog, and the loaded object will be put inside the object that has the prog.

# Macros

Possibly the most important extension on this list, macros help you write more modular code. Basically it allows you to write small snippets than can be reused in other scripts. Just like in C/C++ it's a straight forward text substitution. You can think of it like this. Whenever the preprocessor encounters a macro call, it will replace that call with the macro's body.

Consider this macro:

    -- Randomly drop one of three objects. Takes 3 arguments which must all be
    -- vnums to objects.
    def drop_one_of
        if rand(33)
            mpoload $1
        elif rand(50)
            mpoload $2
        else
            mpoload $3
        endif
    enddef

Now you can use this in any script/mudprog, for instance a death prog, like this:

    -- 50% chance of dropping something
    if rand(50)
        macro drop_one_of 4002 1245 14508
    endif

So whenever the mob dies, there's a 50% chance that it'll drop the one of the objects with vnum 4002, 1245, or 14508. Note the use of arguments, which is the key to reusability. ``$1`` is the first argument, ``$2`` is the second, etc. There's no upper limit.

You can use a macro from another macro, allowing you do create small building blocks. But be careful so you don't get circular dependencies. The code has safeguards against it so it won't freeze the mud in some permanent loop, but the script won't run.

### Global macros

To use the same macro in multiple progs you need to put it in some global repository. You can do this with the ``macro`` command (in-game command, not the mudprog keyword with the same name). When you do ``macro add`` you will create a new entry in said repository. The entry is simply a text document, no magic beyond that. You can have one macro per entry, or you can alternatively have multiple macros in the same entry (ie, the same text document). It's purely a matter of organization and taste. Either way, all macros must be inside ``def-enddef`` blocks. Anything outside such blocks will be ignored.

### Local macros

In some cases you might prefer to keep a macro local to some specific mudprog. Just put the macro definition somewhere in the script:

    if something
        macro do_something
    else
        macro do_something_else
    endif

    def do_something
        mpecho I'm doing something.
    enddef

    def do_something_else
        mpecho I'm doing something else.
    enddef

Two gotchas: Firstly, don't put the macro definition in the middle of some other block. It will actually work in the current implementation, but it may not be supported in the future. And more importantly, it only makes your code more confusing. Secondly, put your macro definitions at the bottom of the script. There's a current bug that causes a crash if your script begins with a macro definition. I'll hopefully address that at some point, but it's not considered urgent.


### Documentation

Wherever you put your macro, I highly recommend attaching a comment in front of it, explaining its intent and any arguments it takes. See the start of this section for an example.
