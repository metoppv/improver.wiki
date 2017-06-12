
# Running IMPROVER at your site

IMPROVER should 'just work' when the software requirements are met, the code is downloaded and the `bin/` directory put in your PATH.

However, if you have particular requirements e.g. non-default Python environments, you can specify them in an `etc/site-init` script. This is a bash script that gets invoked before any IMPROVER sub-commands can run. You can also specify an acceptance test directory containing (manually added by you) real life input and output data.

## etc/site-init example

```bash
#!/bin/bash

set -eu

# Load a particular version of Python. You can do this however you want - modules, modifying PATH, etc.
module load pythonlatest

# Set a default location for IMPROVER_ACC_TEST_DIR to pick up input and output test files.
export IMPROVER_ACC_TEST_DIR=${IMPROVER_ACC_TEST_DIR:-$HOME/improver_acc_tests/}
```

## Input data for acceptance tests

To run all IMPROVER tests, you will need some input (and output) test data. You may be able to obtain this from us, or it may be more suitable to create your own. Make sure you set up a test data directory in your `etc/site-init` as detailed above (or that someone else has done so).

You can do this by looking at the details of the tests.

For example, to make your own set of data for the `tests/improver-nbhood/02-basic.bats` test, read the test carefully, then grab a field (e.g. precipitation) from your model, apply a threshold to put the data values in the range 0 -> 1, and then dump it as NetCDF. This is your input file. You can then run `improver nbhood --radius-in-km=20 INPUT_FILE OUTPUT_FILE` (same as the test), where INPUT_FILE is the path to your new input file and OUTPUT_FILE is the path to the new output file to be created. Check that the output file is what you would expect!

Place the input file under your test data directory under `nbhood/basic/input.nc` and the output file under `nbhood/basic/kgo.nc` (KGO standing for Known Good Output). Those paths are taken from the test script. The test should then pass successfully when you run `improver tests`.

