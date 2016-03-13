The idea comes from:

1. Comprehensive Perl Archive Network (CPAN), CRAN (R-language), CTAN (TeX).
2. Java packages and build systems (Maven).
3. C++ Modules Proposals and presentations by Gabriel Dos Reis.

In the beginning project aimed on C++ project with Modules only. So, the project should evolve by their release. But during development, CPPAN shows great capabilities of handling current C++98/C++11/C++14 projects and even some C libraries.

General principles of CPPAN are listed below. (They can be violated by some projects, but they'are still working.)

1. Use of [semantic versioning](http://semver.org).
2. Zero-configure (zero-conf.) projects. Projects should contain their configurations in headers (relying on toolchain macros) or rely on CPPAN utilities (differerent checkers in configuration file) or have no config steps at all (header only projects). Still CPPAN provides inlining of user configuration steps, compiler flags etc.
3. Dependencies: "All or Nothing" rule. Many projects have optional dependencies. In CPPAN they should list them and they'll be always included to the build or not included at all. So, no optional dependencies.