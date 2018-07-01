On a Fedora, the build dependencies for astroid are below.

### webkit1 version


```bash
dnf install scons notmuch-devel boost-devel glibmm24-devel webkitgtk-devel webkitgtk3-devel libsass-devel gmime-devel gtkmm30-devel gobject-introspection-devel libpeas-devel gcc-c++
```

* Confirmed working in : Fedora 24, Fedora 26

### webkit2 version (see webkit2 branch, work in progress, not released)

```bash
dnf install scons notmuch-devel boost-devel glibmm24-devel webkitgtk4-devel libsass-devel gmime30-devel gtkmm30-devel gobject-introspection-devel libpeas-devel gcc-c++ protobuf-devel
```