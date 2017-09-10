# Code style used in qigidoc4 project

Digidoc4 is a refresh of existing [Digidoc3 client](https://github.com/open-eid/qdigidoc) and [ID-card utility](https://github.com/open-eid/qesteidutil) projects. It reuses some of the classes defined in these projects and because of that code formatting rules used in the project are based on the formatting conventions of [qt-common](https://github.com/open-eid/qt-common), [qdigidoc](https://github.com/open-eid/qdigidoc) and [qesteidutil](https://github.com/open-eid/qesteidutil) projects.
See also convensions of other projects, e.g. [Google code style](https://google.github.io/styleguide/cppguide.html).

## Rules

* Use tabs, not spaces, for idents (from qt-common)
* Use braces on separate lines (from qt-common)
* Naming rules (from qt-common):
  * Types (classes, structs, enums) and enum literals use [CamelCase](https://en.wikipedia.org/wiki/Camel_case)
  * functions and variable names use mixedCase
  * \#define-s use UPPER_CASE
* Use std::unique_ptr & friends instead of raw pointers where-ever possible
* Use "#pragma once" as include guard instead of #define-s
* Always surround body of if statement / loop etc with curly braces
  * Especially if / else clauses where one branch uses braces 
  * Exception: one-liners like `if( rc == -1 ) return false;`, or case statements in switch
* Use modern C++ constructs like 
  * [override specifier](http://en.cppreference.com/w/cpp/language/override) for virtual function overrides
  * [explicit specifier](http://en.cppreference.com/w/cpp/language/explicit) to disable implicit conversions
  * [range-based loops](http://en.cppreference.com/w/cpp/language/range-for)
  * [lambdas](http://en.cppreference.com/w/cpp/language/lambda)
  * [aggregate (braced) initialization - especially for vectors/lists](https://google.github.io/styleguide/cppguide.html#Braced_Initializer_List)
  * [explicitly defaulted and deleted functions](https://msdn.microsoft.com/en-us/library/dn457344.aspx)
* Preferably [write short functions](https://google.github.io/styleguide/cppguide.html#Write_Short_Functions).
* For connecting QT signals and slots prefer [function pointers](https://woboq.com/blog/new-signals-slots-syntax-in-qt5.html)
* Check and fix compiler warnings

To be agreed:

* Naming of UI fields - do we use common prefix for each type of widget,
 e.g. labelGivenNames and buttonSign (or lblGivenNames, btnSign)? 
* Placing of parenthesis for function calls, if / for / ... statements
  * qt-common uses style where whitespace is placed after opening brace and before closing, like `if( ev->type() == QEvent::MouseButtonRelease )` and `setText( hoverLink );`
  * vs `if (style & Mojo)`
* Use of namespaces?
