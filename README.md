# nanobench - Microbenchmarking C++ library

This is a `build2` package repository for [`nanobench`](https://github.com/martinus/nanobench),
a platform independent microbenchmarking library for C++11/14/17/20.

This file contains setup instructions and other details that are more
appropriate for development rather than consumption. If you want to use
`nanobench` in your `build2`-based project, then instead see the accompanying
[`PACKAGE-README.md`](libnanobench/PACKAGE-README.md) file.

The development setup for `nanobench` uses the standard `bdep`-based workflow.
For example:

```
git clone --recurse-submodules https://github.com/build2-packaging/nanobench.git
cd nanobench

bdep init -C @gcc cc config.cxx=g++
bdep update
bdep test
```
