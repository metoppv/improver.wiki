## What is an IMPROVER CLI?

An IMPROVER command line interface (CLI) is a Python module located in `improver/cli` that uses [clize](https://github.com/epsy/clize) to provide both a command line interface and a Python function interface.
Clize automatically handles command line argument parsing, errors and help, including generated `--help` text based on the Python docstring.

When called as a Python function, input and output are via [Iris](https://github.com/SciTools/iris) cubes.
When run from the command line, input and output are via netCDF files which are loaded and saved by Iris. These netCDF files contain a single cube with an ensemble-CDF related dimension as the first dimension - one of realization, percentiles, or probability over thresholds.

IMPROVER CLI utilities invoke one or more plugin classes and produce a result.
For example, `improver/cli/nbhood.py` applies a neighbourhood processing plugin using code from `improver/nbhood.py`.

## IMPROVER plugins

Plugins are Python classes with unit tests. See the [code style guide](https://github.com/metoppv/improver/wiki/Code-Style-Guide#plugins) section on plugins for more information.

## Command line testing

IMPROVER CLIs should have corresponding acceptance tests located in `improver_tests/acceptance`.
These tests are written using the [pytest](https://docs.pytest.org/en/latest/) test framework.

The point of acceptance tests is to provide reference test data to explain and test normal use of the CLI.
These acceptance tests consist of reference NetCDF input files and a 'known good output' (KGO) NetCDF output file.

See the [Running at your site](https://github.com/metoppv/improver/wiki/Running-at-your-site#test-suite) page for information on how to run the acceptance tests.

## Acceptance test checksums

The input and output files are identified by checksums listed in [improver_tests/acceptance/SHA256SUMS](https://github.com/metoppv/improver/blob/master/improver_tests/acceptance/SHA256SUMS).
Changes to the checksum file in the code repository identify when changes are made to the code requiring corresponding changes to the data files.
The acceptance test data files are maintained internally in a Met Office repository, with the directory structure being based on the CLI plugin names.

Minimising the usage of input and output data files is desirable in the future, as described in issue [#1218](https://github.com/metoppv/improver/issues/1218).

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