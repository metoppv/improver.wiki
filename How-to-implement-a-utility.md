# How to implement an IMPROVER command line utility

## What do you mean by command line utility?

A `bin/improver-XXXXX` script that takes some options and/or arguments, invokes one or more plugins (classes) under `lib/improver/....`, and returns a result. For example, `bin/improver-nbhood` applies a neighbourhood processing plugin (currently under `lib/improver/nbhood.py`) to a cube loaded from an input filepath and dumps a new, neighbourhood-processed cube to the output filepath.

## Plugin(s)

Python classes with unit tests:

See https://github.com/metoppv/improver/wiki/Code-Style-Guide#plugins

These should normally take Iris cubes as input and output. To obtain Iris cubes from somewhere, you need a command line utility.

## Command line utility

These should be under `bin/improver-XXXXXX` where `XXXXXX` is the name of the utility (e.g. `nbhood`, `threshold`, `ecc`). They should have sensible options and or arguments.

## Command line testing

Command line utilities should have tests, both to test the interface and to run a couple of realistic acceptance tests. See e.g. the tests under `tests/improver-nbhood` for examples. You should have one test for the help option (to document the interface) and at least one acceptance test. The point of acceptance tests is not to replicate the unit tests and test edge cases, but to provide reference test data for input and a known good output data.
