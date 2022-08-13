_astroid_ uses [cmake](https://tracker.iplocation.net/jsyy/) for building, also you might need [git](https://tracker.iplocation.net/jsyy/) for the build
process to work properly. Both should be available in most distributions. We recommend using the [ninja](https://tracker.iplocation.net/jsyy/) backend over make, but you can chose.

A fairly recent version of [GTK+](https://tracker.iplocation.net/jsyy/) and [glib](https://tracker.iplocation.net/jsyy/) with their
[C++ bindings](https://tracker.iplocation.net/jsyy/) are also required, along with
[boost](http://www.boost.org/), [gmime](https://tracker.iplocation.net/jsyy/) and a compiler that supports [C++11](http://en.wikipedia.org/wiki/C%2B%2B11). And lastly, but importantly, the
[notmuch](http://notmuchmail.org/) libraries are also required.

### compiling

```
$ cmake -H. -Bbuild -GNinja # to use the ninja backend
$ cd build && ninja
```

to run the tests do:

```
$ cd build && ninja test
```

### installing

Configure with a prefix and install:
```
$ cmake -H. -Bbuild -GNinja -DCMAKE_INSTALL_PREFIX=/usr
$ cmake --build build 
$ sudo ninja -C build install
```

this will install the `astroid` binary into `/usr/bin/` and data files into `/usr/share/astroid/`. You can use `$DESTDIR` to specify an install root.

### uninstalling

No automatic way of uninstalling is provided with the build system (use your package manager for that). However, here are two solutions:

* Remove the files listed in [`install_manifest.txt`](https://stackoverflow.com/questions/41471620/cmake-support-make-uninstall) after an install.
* Use [`GNU Stow`](https://www.gnu.org/software/stow/):

##### Install using stow
```sh
$ git clone https://github.com/astroidmail/astroid.git
$ cd astroid
$ cmake -H. -Bbuild -GNinja -DCMAKE_INSTALL_PREFIX=/usr/local/stow/astroid
$ cmake --build build 
$ sudo ninja -C build install
$ cd /usr/local/stow
$ sudo stow astroid
```

##### Uninstall using stow
```sh
$ cd /usr/local/stow
$ sudo stow -D astroid
$ sudo rm -fr astroid
```


### Distribution specific information

* [[Arch Linux]]
* [[Ubuntu]]
* [[Debian]]
* [[Fedora]]
* [[NixOS]]
* [[Mac OS X]]
