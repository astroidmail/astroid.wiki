There is a package in AUR: [astroid](https://aur.archlinux.org/packages/astroid/)

## webkitgtk / webkitgtk2

astroid currently depends on webkitgtk which isn't available as binary in Arch Linux' repositories any more. The build from AUR however takes up a lot of time (6-24 hours). So here's a compiled version to install via `pacman -U`:

Compiled with `icu 60.1-1` (newer):
- [webkitgtk 2.4.11-6](https://up.mehl.mx/dl/webkitgtk-2.4.11-6-x86_64.pkg.tar.xz) (SHA256: 8a0a07ba74e107be99ae1a3a61de2ec898abd6193af174e0753d7f833be76eee)
- [webkitgtk2 2.4.11-6](https://up.mehl.mx/dl/webkitgtk2-2.4.11-6-x86_64.pkg.tar.xz) (SHA256: 7706d9e9df5f00a379f5cc4cde5c3e9dd0d745c03fa9623962df15b421e1e686)

You also need [enchant1.6 from AUR](https://aur.archlinux.org/packages/enchant1.6) for this version of webkitgtk.

Compiled with `icu 59.1-2`:
- [webkitgtk 2.4.11-6](https://up.mehl.mx/dl/webkitgtk-2.4.11-6_old_-x86_64.pkg.tar.xz) (SHA256: 6af5e1608de4c7f81f181ac88ea02a804b7071ca8d00c2a1b0ffa977bb262357)
- [webkitgtk2 2.4.11-6](https://up.mehl.mx/dl/webkitgtk2-2.4.11-6_old_-x86_64.pkg.tar.xz) (SHA256: ad0fbe7fe9170a223efae75267dd1b323b662e6fff2e7943d32991085022de1c)

webkitgtk2 shouldn't be needed by astroid but is a byproduct of webkitgtk compilation.
