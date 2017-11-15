Patches and pull-requests (normally against the [master](https://github.com/astroidmail/astroid) branch) should be submitted either as a [pull-request](https://github.com/gauteh/astroid/pulls) here on github or as a patch (or series of) to:

* astroidmail@googlegroups.com
* notmuch@notmuchmail.org

Useful resources on how to contribute to a project using git can be found in the git-book [Contributing to a Project](http://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project), specifically the part about [format-patch](http://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#Public-Project-over-E-Mail) and the [workflow for using different branches](http://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#Public-Project-over-E-Mail) (these will form a pull-request if you choose that path).

Contributions in the form of testing and documentation is also very welcome.

> All contributions must be made under the GNU GPL v3 licence or later.

## Code of conduct

This project adheres to: http://contributor-covenant.org/version/1/4/

## Coding style

Please follow the [[Style]] as well as the general conventions in the source code.

## Tests

We use the [Boost Test](http://www.boost.org/doc/libs/1_57_0/libs/test/doc/html/index.html) suite, refer to the [test/](https://github.com/astroidmail/astroid/tree/master/test) directory for how to set up a test. The [test_generic](https://github.com/astroidmail/astroid/blob/master/test/test_generic.cc) may serve as a starting point. Remember to add the test to [test/.gitignore](https://github.com/astroidmail/astroid/blob/master/test/.gitignore) and [tests/CMakeLists.txt](https://github.com/astroidmail/astroid/blob/master/tests/CMakeLists.txt).

## Code completion in Vim using [YouCompleteMe](https://github.com/Valloric/YouCompleteMe)

1. `cmake -H. -Bbuild -GNinja # makes compile_commands.json`
1. `ln -s build/compile_commands.json . # symlink to source root`

## How to test a pull request

If you need to test a pull request that fixes some issue or implements a feature, you clone the repository from the author and check out the feature branch:
```sh
$ git clone https://github.com/gauteh/astroid # you might have done this already
$ cd astroid.git
$ git pull # or git pull --force in case something broke the history
```

usually you are on the `master` branch. But if you want to check out `feature1` do:
```sh
$ git checkout feature1
$ git pull # maybe add --force
$ cmake -H. -Bbuild -GNinja # if you already have a build dir, this step is not necessary
$ cd build
$ ninja # will re-configure if necessary
$ ninja test # will run tests
$ cd ..
$ build/astroid --no # run the just built astroid bin without automatic polling
```

whenever you have done a new pull, recompile with:
```sh
$ cmake -H. -Bbuild -GNinja # if you do not already have a build dir
$ cd build
$ ninja
```

or just `$ ninja -C build`.


to go back to the master branch (or _update_ the master branch) do:
```sh
$ git checkout master
$ git pull # make sure it's up-to-date
$ ninja -C build # recompile master branch
$ ninja -C build test
```

Always make sure that tests pass before submitting a pull-request.
