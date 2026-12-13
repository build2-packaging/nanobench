# libnanobench - Microbenchmarking C++ library

This is a `build2` package for the [`nanobench`](https://github.com/martinus/nanobench)
C++ library. It provides platform independent microbenchmarking functionality
for C++11/14/17/20.


## Usage

To start using `libnanobench` in your project, add the following `depends`
value to your `manifest`, adjusting the version constraint as appropriate:

```
depends: libnanobench ^4.6.0
```

Then import the library in your `buildfile`:

```
import libs = libnanobench%lib{nanobench}
```


## Importable targets

This package provides the following importable targets:

```
lib{nanobench}
```

The `nanobench.h` header with the implementation compiled into the library.
Do not define `ANKERL_NANOBENCH_IMPLEMENT` in your own source files.


## Configuration variables

This package provides no configuration variables.
