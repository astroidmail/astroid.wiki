* [[Plugins]]
* [[Contributing]]
  + [[Style]]
  + [[Releasing]]

## Debugging using `gdb`

[[Compile|Compiling-and-Installing]] without the `release` option to enable debugging:
```sh
$ cmake -H. -Bbuild -GNinja # (not using release option)
$ ninja -C build
```

Then run astroid using `gdb` (here without starting the automatic polling):

```sh
$ gdb --args build/astroid --no-auto-poll
```

after a crash, type e.g. `bt` at the `gdb` prompt to get a backtrace.

## Profiling using `gprof`

Compile with the `profiling` option:
```sh
$ cmake -DENABLE_PROFILING=ON
```

To profile, run `astroid`:
```sh
$ astroid --no-auto-poll # no automatic polling
```

this creates the file `gmon.out` in the current directory. Use `gprof` to parse the output, and `gprof2dot` and `dot` (part of `graphviz`) to graph the output:

```sh
$ gprof astroid | gprof2dot -s | dot -Tpng -o prof.png
```
