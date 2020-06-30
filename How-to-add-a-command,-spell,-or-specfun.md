# History

In stock codebase adding a command involves coding a do_\*, spell_\* or spec_\* function, declaring it in `mud.hpp` with a `DECLARE_DO_FUN`, `DECLARE_SPELL_FUN` or `DECLARE_SPEC_FUN` macro, adding entries to two different tables, and then compiling.

Some folks found this too awkward and came up with a clever scheme so you didn't have to add the entries to tables. It involved using `dlsym()` to look up the function names in the executable file.

The problem with the `dlsym()` solution is that it's part of the POSIX standard, and therefore not portable to Windows. So I came up with a solution with a Python script generating `tables.cpp` by parsing all the `DECLARE_CMD_FUN`,`DECLARE_SPELL_FUN` and `DECLARE_SPEC_FUN` in `mud.hpp`.

# Steps

1. Create a file in the `src/commands`, `src/spells` or `src/special` directory that will hold your code.
2. Add this new file in `CMakeLists.txt` (you'll quickly understand where). CMake will generate a new Makefile next time you compile.
3. Add the corresponding declaration in `mud.hpp` with `DECLARE_CMD_FUN`, `DECLARE_SPELL_FUN` or `DECLARE_SPEC_FUN` as appropriate.
4. Compile. `src/tables.cpp` will be automatically (re-)generated.
5. Reboot mud.
6. Add it in the game with `cedit` as usual.

Note that you shouldn't edit `src/tables.cpp`, because your changes will be overwritten by the ``make_lookup_table.py`` script next time you compile.
