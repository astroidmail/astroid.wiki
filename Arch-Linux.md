There is a package in AUR: [astroid](https://aur.archlinux.org/packages/astroid/).

**NB**: With only 4GB of memory and a lot of cpus it is wise to pass the option `-j4` or `-j5` to ninja in the `build` hook of the`PKGBUILD` file. To be safe you might even use `-j1` since the compilation time is not that bad.

## webkitgtk

astroid currently depends on webkitgtk which isn't available as binary in Arch Linux' repositories any more. The build from AUR however takes up a lot of time (6-24 hours). So it's helpful to have an already compiled version to install via `pacman -U`.

The Arch Linux CN Community maintains a repository which also contains the latest webkitgtk version. For x86 devices (e.g. most laptops) search for `webkitgtk-3:2.4.11-12-x86_64.pkg.tar.xz` (exact version number can vary, use the most recent one) on [this page](https://cdn.repo.archlinuxcn.org/x86_64/), download it and install it via `sudo pacman -U`.

Details how to add the Arch Linux CN repo to your pacman config can be found [here](https://aur.archlinux.org/packages/webkitgtk).