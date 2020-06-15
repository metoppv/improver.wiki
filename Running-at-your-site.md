## Environment setup

IMPROVER should 'just work' when the software requirements are met, the code is downloaded and the `bin/` directory put in your PATH. There is currently no `setup.py` installation procedure.

Required dependencies are listed in `environment.yml` for [installation](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) using [conda](https://docs.anaconda.com/anaconda/install/). The `environment.yml` in the repository is used to run the test suite on Github actions, so this conda environment file should stay up to date with any dependency changes.

If you have particular setup requirements such as [environment modules](https://modules.readthedocs.io/en/latest/), you can specify them in an `etc/site-init` script. This is a bash script that is sourced before IMPROVER sub-commands are run via the `bin/improver` top level command.

Example `etc/site-init` script:
```bash
#!/bin/bash
set -eu
# Load a particular version of Python. You can do this however you want - modules, modifying PATH, etc.
module load pythonlatest
# Set a default location for IMPROVER_ACC_TEST_DIR to pick up input and output test files.
export IMPROVER_ACC_TEST_DIR=${IMPROVER_ACC_TEST_DIR:-$HOME/improver_acc_tests/}
```

## Input data

IMPROVER processes standardised data in NetCDF format.

The main Met Office weather models have data available on [Amazon Web Services Open Data registry](https://registry.opendata.aws/uk-met-office/) which is Creative Commons BY-NC-ND licenced (free to use for non-commercial purposes) and compatible with IMPROVER.

There are some examples of how to retrieve and use the data on the [Met Office aws-earth-examples Github repository](https://github.com/MetOffice/aws-earth-examples).
The [getting started Jupyter notebook](https://github.com/MetOffice/aws-earth-examples/blob/master/examples/1.%20Getting%20Started.ipynb) in that repository also provides examples of the data structure.

## Test suite

Tests can be run from the top-level directory using bin/improver-tests or directly using [pytest](https://docs.pytest.org/en/latest/).

The unit tests use data which is included in the test code and these tests are quick to run.
Unit tests are run as part of the test suite on [Github actions](https://github.com/metoppv/improver/actions).

```sh
# Run unit tests via improver-tests wrapper
bin/improver-tests unit
# Use pytest directly with marker to run only the unit tests
pytest -m 'not acc'
```

The CLI (command line interface) acceptance tests use known good output (KGO) files on disk for validating that the behaviour is as expected.
These data files are large, so the acceptance tests are not run on Github actions.
Contact a [Met Office IMPROVER contributor](https://github.com/metoppv/improver/commits/master) to arrange for a copy of the acceptance test input and output files.

The path to the acceptance test data is set using the `IMPROVER_ACC_TEST_DIR` environment variable.
Acceptance tests will be skipped if this environment variable is not defined.

```sh
export IMPROVER_ACC_TEST_DIR=/path/to/acceptance/data
# Use pytest marker to run only the acceptance tests
pytest -m acc
# Acceptance tests can be run significantly faster in parallel using the pytest-xdist plugin
pytest -n 8
```