CPPAN use [CMake](cmake.org) build system at the moment. Minimum required version is 3.0. Later other build systems can be added.

We'll describe initial setup and usage based on this demo project https://github.com/cppan/demo_project.

To start work with cppan install its client into the system. On all systems and work can be done without root privileges.
1. Create your project's initial structure, `CMakeLists.txt` file etc.
2. Create `cppan.yml` file in the project's root directory.
3. Open it and write dependencies on which your project depends.

`cppan.yml` files use YAML syntax which is very simple. Example of this file can be:

    dependencies:
        pvt.cppan.demo.gsl: master
        pvt.cppan.demo.yaml_cpp: "*"

        pvt.cppan.demo.boost.asio: "*"
        pvt.cppan.demo.boost.filesystem: "*"
        pvt.cppan.demo.boost.log: "*"

`dependencies` directory tells the CPPAN which projects used by you project.
