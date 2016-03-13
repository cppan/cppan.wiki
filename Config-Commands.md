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

### exclude_from_build

Sometimes you want to ship a source file, but do not want to include it into build. Maybe it will be conditionally included from config header or whatever.

    exclude_from_build: # from boost.thread
      - src/pthread/once_atomic.cpp

### options

In `options` you can provide predefined macros for specific configurations.
`any`, `static` and `shared` are available.
Inside them you can use `definitions` to provide compile defines. You must write `public` or `private` near each define. `private` is only for current library. `public` define will see all users and the current lib.

    options: # from boost.log
        any:
          definitions:
            public: BOOST_LOG_WITHOUT_EVENT_LOG
            private: BOOST_LOG_BUILDING_THE_LIB=1
        shared:
          definitions:
            public: BOOST_LOG_DYN_LINK
            private: BOOST_LOG_DLL
    
But try to minimize use of such options.

### pre_sources, post_sources, post_target, post_alias

You can provide your custom build system insertions with these directives.

    post_sources: | # custom step from boost.config
      if (WIN32)
        file(WRITE ${CMAKE_CURRENT_SOURCE_DIR}/include/boost/config/auto_link.hpp "")
      endif() 

Can be used in options too near with `definitions`.