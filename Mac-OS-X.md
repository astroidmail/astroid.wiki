To install using [Homebrew](https://brew.sh/), see https://github.com/astroidmail/homebrew-astroid.

### Development

To build astroid manually install dependecies as defined in the formula above, and use `brew sh` to set up the build environment:

```
$ cd astroid.git
$ brew sh
$ mkdir build
$ cd build
$ cmake -GNinja .. -D.... # mac specific flags (see formula)
$ ninja
```
