* [[Plugins]]
* [[Contributing]]
  + [[Style]]
  + [[Releasing]]

## Debugging using `gdb`

[[Compile|Compiling-and-Installing]] without the `--release` option to enable debugging:
```sh
$ meson build # (not using -Dbuildtype=release)
$ ninja -C build
```

Then run astroid using `gdb` (here without starting the automatic polling):

```sh
$ gdb --args build/astroid --no-auto-poll
```

after a crash, type e.g. `bt` at the `gdb` prompt to get a backtrace.

## Profiling using `gprof`

Compile with the `--profiler` option:
```sh
$ scons --profiler
```

To profile, run `astroid`:
```sh
$ astroid --no-auto-poll # no automatic polling
```

this creates the file `gmon.out` in the current directory. Use `gprof` to parse the output, and `gprof2dot` and `dot` (part of `graphviz`) to graph the output:

```sh
$ gprof astroid | gprof2dot -s | dot -Tpng -o prof.png
```
