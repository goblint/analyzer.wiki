In order to analyze programs with the OSEK concurrency model, you need to specify the path to the OIL configuration file with `--oil path/to/file.oil`, which is short for `--set ana.activated "[['base', 'escape', 'fmode', 'OSEK', 'OSEK2', 'stack_trace_set']]" --sets ana.osek.oil path/to/file.oil`.

Goblint expects interrupts and task to be constructed by adding pre- and/or suffixes.
These affixes can be specified using `--sets ana.osek.isrprefix myprefix`, `--sets ana.osek.taskprefix myprefix` and `--sets ana.osek.isrsuffix mysuffix`, `--sets ana.osek.tasksuffix mysuffix`.
The default value for the prefixes is `function_of_`.

In case the macro definitions for ISR and TASK are present in the input source code, additionally set `--disable ana.osek.def_header`. Otherwise Goblint will generate definitions with the given affixes.

If you want to use the flag analysis, use `--sets ana.osek.flags[+] myflag`. Goblint will then attempt to remove data race warnings based on the value of `myflag`.