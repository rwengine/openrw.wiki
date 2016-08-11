The current code base has inconsistent style.

New source code should follow this style, unless something is not mentioned in which case the [Google C++ style](https://google.github.io/styleguide/cppguide.html) should be used.

### Style
* 1 tab per indent
* space between keywords and other syntax. e.g.:
  * ``if (expr)`` *not* ``if(expr)``
* Braces always on a new line for:
  * namespaces
  * classes / structs
  * functions
* Braces can be placed on the same line for
  * flow-control scopes. e.g.:
    * ``if (expr) {`` or ``else {``

### Naming
* Use ``struct`` for data structures with ideally just a ctor
* Use ``class`` for complex objects
* class members should be prefixed with ``m_``. e.g.:
  * ``m_health``
  * ``m_finalCountdown``
* Use camelCase for member functions.
* Constants and magic numbers should be prefixed with ``k``. e.g.:
  * ``kDefaultHealth``
  * ``kDefaultBindings``

### Asserts & Debugging
* use RW_UNIMPLEMENTED macro in ``rw/defines.hpp``
* use RW_CHECK for non-fatal assertions
