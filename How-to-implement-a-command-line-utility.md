# How to implement an IMPROVER command line utility

## What do you mean by command line utility?

A `bin/improver-XXXXX` script that takes some options and/or arguments, invokes one or more plugins (classes) under `lib/improver/....`, and returns a result. For example, `bin/improver-nbhood` applies a neighbourhood processing plugin (currently under `lib/improver/nbhood.py`) to a cube loaded from an input filepath and dumps a new, neighbourhood-processed cube to the output filepath.

## Plugin(s)

Python classes with unit tests:

See https://github.com/metoppv/improver/wiki/Code-Style-Guide#plugins

These should normally take Iris cubes as input and output. To obtain Iris cubes from somewhere, you need a command line utility.

## Command line utility

These should be under `bin/improver-XXXXXX` where `XXXXXX` is the name of the utility (e.g. `nbhood`, `threshold`, `ecc`). They should have sensible options and or arguments. When they deal with model data (as opposed to e.g. ancillary files) they should expect NetCDF containing a single cube with an ensemble-CDF related dimension as the first dimension - one of realization, percentiles, or probability over thresholds.

## Command line testing

Command line utilities should have tests, both to test the interface and to run a couple of realistic acceptance tests. See e.g. the tests under `tests/improver-nbhood` for examples. These tests are written under the [BATS](https://github.com/sstephenson/bats) test framework, which is essentially decorated Bash.

Create a new subdirectory under `tests/` for your utility (e.g. `tests/improver-foobar/`).

Underneath that subdirectory, you should have one test for the help option (to document the interface). You should be able to copy one of the existing tests from another utility and then modify it.

You should also have at least one acceptance test (but don't go overboard). The point of acceptance tests is not to replicate the unit tests and test edge cases, but to provide reference test data to explain and test normal use of the script.

### How to write an acceptance test

Look at some of the existing acceptance tests for inspiration and figure out which command you will run, and the input file you would like to use.

Make sure acceptance tests data directory is set up at your site (see https://github.com/metoppv/improver/wiki/Running-at-your-site), or your copy of it, with the correct `IMPROVER_ACC_TEST_DIR` environment variable set up to override the default. 

Create a new subdirectory in that directory corresponding to the name of your utility minus the `improver-` prefix (e.g. `nbhood` for `improver-nbhood`. Create another subdirectory underneath that for the name of the test (e.g. `basic` for `02-basic.bats`). You should then create an `input.nc` file under there and then generate a `kgo.nc` file there using the same command you will test with.
