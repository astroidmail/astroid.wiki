There is a package in AUR: [astroid](https://aur.archlinux.org/packages/astroid/)

## webkitgtk

astroid currently depends on webkitgtk which isn't available as binary in Arch Linux' repositories any more. The build from AUR however takes up a lot of time (6-24 hours). So here's a compiled version to install via `pacman -U`:

### Latest compiled webkit1:
- 2017-12-19: [webkitgtk 2.4.11-6](https://up.mehl.mx/dl/webkitgtk-2.4.11-6_DEZ_-x86_64.pkg.tar.xz) (SHA256: 87215f2cd6d3d264430ccee98a84b6578a281b812e7cf0416c91d735448de5cd)

~~You also need [enchant1.6 from AUR](https://aur.archlinux.org/packages/enchant1.6) for this version of webkitgtk. Alternatively, use [this modified PKGBUILD](https://p.mehl.mx/?0794073d20d919d9#Ci9p/d7x2+2cHn2UrCdRRI16qj36SX/pPI40pAVYnGs=) which downloads a patch designed to make compilation work with enchant2.~~ The latest version of webkitgtk in AUR is not patched for enchant 2.x.

### Older versions of webkit1
- 2017-11-29: [webkitgtk 2.4.11-6](https://up.mehl.mx/dl/webkitgtk-2.4.11-6_NOV_-x86_64.pkg.tar.xz) (SHA256: 6af5e1608de4c7f81f181ac88ea02a804b7071ca8d00c2a1b0ffa977bb262357)

