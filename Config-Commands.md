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

or just

    files: include/.*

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

Include directories are needed by your project and project users. You must always write `private` or `public` keywords. `private` include dirs available for your lib only. `public` available for your lib and its users.

    include_directories: # boost.math example
      public:
        - include
      private:
        - src/tr1

### license

Include license file if you have it in the project tree.

    license: LICENSE.txt

### root_directory

When adding version from remote file (archive) often there is a root dir inside the archive. You can use this directive to specify a path to be added to all relative files and dirs.

    root_directory: sqlite-amalgamation-3110000 # sqlite3 example

### 