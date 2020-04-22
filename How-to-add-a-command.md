# History

In stock codebase adding a command involves coding a do_* function, declaring it in `mud.hpp` with a `DECLARE_DO_FUN` macro, adding entries to two different tables, and then compiling.

Some folks found this too awkward and came up with a clever scheme so you didn't have to add the entries to tables. It involved using `dlsym()` to look up the function names in the executable file.

The problem with the `dlsym()` solution is that it's part of the POSIX standard, and therefore not portable to Windows. So I came up with a solution with a Python script generating `tables.cpp` by parsing all the `DECLARE_CMD_FUN` and `DECLARE_SPELL_FUN` in `mud.hpp` (but not the `DECLARE_SPEC_FUN` entries at the time of writing).

# Steps

1. Create a file in the `src/commands` or `src/spells` directory that will hold your code.
2. Add it in `CMakeLists.txt` (you'll quickly understand where). CMake will generate a new Makefile next time you compile.
3. Add the corresponding declaration in `mud.hpp` with `DECLARE_CMD_FUN` or `DECLARE_SPELL_FUN` as appropriate.
4. In the main directory, run `python make_lookup_table.py` to generate a new `tables.cpp` file. Depending on your system you may need to type `python3` instead of just `python`. I have only tested the script with Python 3.
5. Compile.
6. Reboot mud.
7. Add it in the game with `cedit` as usual.
