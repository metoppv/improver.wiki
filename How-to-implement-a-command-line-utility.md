# How to implement an IMPROVER command line utility

## What do you mean by command line utility?

A `bin/improver-XXXXX` script that takes some options and/or arguments, invokes one or more plugins (classes) under `improver/....`, and returns a result. For example, `bin/improver-nbhood` applies a neighbourhood processing plugin (currently under `improver/nbhood.py`) to a cube loaded from an input filepath and dumps a new, neighbourhood-processed cube to the output filepath.

## Plugin(s)

Python classes with unit tests:

See https://github.com/metoppv/improver/wiki/Code-Style-Guide#plugins

These should normally take Iris cubes as input and output. To obtain Iris cubes from somewhere, you need a command line utility.

## Command line utility

These should be under `bin/improver-XXXXXX` where `XXXXXX` is the name of the utility (e.g. `nbhood`, `threshold`, `ecc`). They should have sensible options and or arguments. When they deal with model data (as opposed to e.g. ancillary files) they should expect NetCDF containing a single cube with an ensemble-CDF related dimension as the first dimension - one of realization, percentiles, or probability over thresholds.

## Command line testing

Command line utilities should have tests, both to test the interface and to run a couple of realistic acceptance tests. See e.g. the tests under `improver_tests/acceptance` for examples. These tests are written using the [pytest](https://docs.pytest.org/en/latest/) test framework.

The point of acceptance tests is to provide reference test data to explain and test normal use of the script.

### How to write an acceptance test

Look at some of the existing acceptance tests for inspiration and figure out which command you will run, and the input file you would like to use.

Make sure acceptance tests data directory is set up at your site (see https://github.com/metoppv/improver/wiki/Running-at-your-site), or your copy of it, with the correct `IMPROVER_ACC_TEST_DIR` environment variable set up to override the default. 

Create a new subdirectory in that directory corresponding to the name of your utility minus the `improver-` prefix (e.g. `nbhood` for `improver-nbhood`. Create another subdirectory underneath that for the name of the test (e.g. `basic` for `02-basic.bats`). You should then create an `input.nc` file under there and then generate a `kgo.nc` file there using the same command you will test with.

### Running acceptance tests

The path to the acceptance test data is set using the `IMPROVER_ACC_TEST_DIR` environment variable.
Acceptance tests will be skipped if this environment variable is not defined.

```sh
export IMPROVER_ACC_TEST_DIR=/path/to/acceptance/data
# Use pytest marker to run only the acceptance tests
pytest -m acc
```

### Updating acceptance test data

Updating acceptance test data is controlled by the `RECREATE_KGO` environment variable.

The checksum test `improver_tests/acceptance/test_checksums.py` will detect addition and deletion of acceptance test data files, as well as changes to file contents.
`RECREATE_KGO` needs to be set in order to update the checksum file, even if only input data is being updated. 
Tests will not run unless the initial checksum is correct - hence if new input data has been added, the checksum file must be updated before new output can be generated (if doing so via pytest).

```sh
export IMPROVER_ACC_TEST_DIR=/path/to/acceptance/data
# Define path for new KGO files
export RECREATE_KGO=/path/to/new/kgos
# Run the checksum test to pick up any modified input files and update the checksum file.
# This test will initially produce a fail result due to the existing checksum file being out of date.
# However, that initial run will update the checksum file and subsequent re-runs of the same test should pass.
pytest improver_tests/acceptance/test_checksums.py
# Run the tests that will produce differing output
pytest -m acc -k combine
# Run the checksum test to pick up any modified output files and update the checksum file
pytest improver_tests/acceptance/test_checksums.py
```

Updating acceptance test data should not be used as a lazy way of making tests work.
Even when large numbers of files need to be changed, it is important that only the specific files are changed rather than blindly replacing all KGOs.
The updated KGO files should be inspected manually to ensure the changes are as expected.