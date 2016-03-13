This page describes `cppan.yml` command file and its directives.

### files

In `files` directive you specify what files to include into the distributable package. It can be a regex expression or a relative file name.

    files:
        - include/.*
        - src/.*
or

    files:
        - sqlite3.h
        - sqlite3ext.h
        - sqlite3.c

### dependencies

`dependencies` contains a list of all dependencies required by your project. Can be `private` and `public`. `public` are exported when you add you project to C++ Archive Network. `private` stays private and can be used by your project's tools and other stuff.

For example when you develop an application, you want to add unit tests, regression tests, benchmarks etc. You can specify test frameworks as dependencies too. For example, `pvt.cppan.demo.google.googletest.gtest` or `pvt.cppan.demo.google.googletest.gmock`.

But when you develop a library and want export it to CPPAN, you won't those libraries in the public dependency list.
You can write:

    dependencies:
      public:
        org.boost.filesystem
      private:
        pvt.cppan.demo.google.googletest.gtest

By default all deps are public.

    dependencies:
        org.boost.filesystem # public
        pvt.cppan.demo.google.googletest.gtest # public now

### include_directories

Include directories needed by your project and project users. You must always write `private` or `public` keywords. `private` include dirs available for your lib only. `public` available for your lib and its users.

    include_directories: # boost.math example
      public:
        - include
      private:
        - src/tr1