There is a package in AUR: [astroid](https://aur.archlinux.org/packages/astroid/)

## webkitgtk / webkitgtk2

astroid currently depends on webkitgtk which isn't available as binary in Arch Linux' repositories any more. The build from AUR however takes up a lot of time (6-24 hours). So here's a compiled version to install via `pacman -U`:

- [webkitgtk 2.4.11-6](https://up.mehl.mx/dl/webkitgtk-2.4.11-6-x86_64.pkg.tar.xz) (SHA256: 6af5e1608de4c7f81f181ac88ea02a804b7071ca8d00c2a1b0ffa977bb262357)
- [webkitgtk2 2.4.11-6](https://up.mehl.mx/dl/webkitgtk2-2.4.11-6-x86_64.pkg.tar.xz) (SHA256: ad0fbe7fe9170a223efae75267dd1b323b662e6fff2e7943d32991085022de1c)

webkitgtk2 shouldn't be needed by astroid but is a byproduct of webkitgtk compilation.

Alternative compiled package of webkitgtk2:
- [webkitgtk2 2.4.11-6](https://mrblog.nl/files/2017/09/webkitgtk2-2.4.11-6-x86_64.pkg.tar.xz) (SHA256: 7e8ee43fb4bc0601fa9d7ebef21eb5cf408e24db50cc34f85cbd4cf3842f0db4)