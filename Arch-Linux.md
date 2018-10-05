There is a package in AUR: [astroid](https://aur.archlinux.org/packages/astroid/).

**NB**: With only 4GB of memory and a lot of cpus it is wise to pass the option `-j4` or `-j5` to ninja in the `build` hook of the`PKGBUILD` file. To be safe you might even use `-j1` since the compilation time is not that bad.
