# IMPROVER code style guide

## General style
In general, follow the Google style guide, which is very sensible: https://google.github.io/styleguide/pyguide.html.

Be aware that code must pass the `pep8` automated test, and our implementation of Codacy on GitHub (coming soon) will give you a mark based around `pylint` (with some caveats). A pylint score of >8 is OK, >9 is good - skip pylint-misled errors for e.g. numpy (e.g. with `pylint --extension-pkg-whitelist=numpy`).

### Modular code
Encapsulate non-trivial code in classes with unit tests in modules less than 1000 lines (ideally). If it is a lot of related code (for example >2-3 modules at >2000 lines apiece), consider making a package of modules. This is especially true if you think that the code will grow later.

### Unit Testing
Add unit tests for functions and methods of classes where reasonable. You should add a unit test if the logic in the function or method is not reasonably obvious from just looking at it. Unit tests can be annoying and take time to write, but they usually save time in the long run and help document the effect of your code.

Unit tests should:
1. Ensure the correct output is generated in good cases.
2. Raise exceptions as required for bad cases.
3. Consider edge cases e.g. cubes with different input dimensions.

## Plugins

Plugins (classes) should be an example of a non-trivial algorithm or set of algorithms for a particular purpose. They should be set up via the `__init__` method and then invoked on a particular iris Cube `cube` using `process(cube)`. In some limited cases an iris `CubeList` may be preferable. Avoid writing code that can do both.

## Command Line Interface (CLI)
Add a command line interface (`bin/improver-*`) when code is intended to be used as a standalone utility or executable within a suite context (e.g. wind downscaling, neighbourhood processing, spot data extraction).

### CLI Acceptance Tests
Command line interfaces (`bin/improver-*`) should be tested to at least a limited extent (full functionality is tested as part of the unit tests). Testing should have reference acceptance tests (at least within the core team's building). This consists of a reference NetCDF input file and a 'known good output' NetCDF output file. Add a test using BATS to take an input file, transform and save an output file, and compare to the known good output file. The test should skip if the input file is not available. See other CLI tests.

## Constants
If you are adding a constant and it is very specific to a particular piece of code, include it in that code (example: Von Karman's constant for wind downscaling). If it could apply to more than one piece of code (e.g. G - gravitational constant) then put it in lib/improver/constants.py.

## Variable Names
2-letter variable names are OK if they are obvious quantities (e.g. `dx` or `dt`).
