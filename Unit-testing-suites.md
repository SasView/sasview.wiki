# Unit tests in SasView

Two unit test suites exist within SasView; one to test the calculations performed in the [sascalc](https://github.com/SasView/sasview/tree/main/src/sas/sascalc) package and another to test the GUI behavior in the [qtgui](https://github.com/SasView/sasview/tree/main/src/sas/qtgui) package. The sascalc unit tests are housed in the [test package](https://github.com/SasView/sasview/tree/main/test) in the base directory of SasView. The GUI unit tests are housed within each subpackage of the qtgui package in a directory named `UnitTesting`.

A successful sasview build requires the sascalc unit tests are successful. Currently, the qtgui tests are checked during the build, but not all are currently passing. Work is underway to fix this issue and can be tracked with [issue #1732](https://github.com/SasView/sasview/issues/1732).

Any new GUI or calculation features should come with unit tests and all new tests must pass. Any existing tests that are currently succeeding should continue to pass. Fixing existing, failing unit tests while working on the same or similar part of code is encouraged.

## Calculation tests

Unit tests for the sascalc package are held within the `/test/` directory in the base directory of the sasview repository. Each subdirectory in the test directory houses tests specific to each subpackage in sascalc. There are two scripts available to run the unit tests, one that runs the entire test suite and another that runs tests from a specific test file.

To run all tests from the base sasview directory: `python test\utest_sasview.py`

To run a single test package from the base sasview directory: `python test\run_one.py <test_package>`. The `test_package` can be either an absolute path to a python file or a relative path from the location the script was run.

## GUI tests

Unit tests for the qtgui package are housed within each subpackage and should be specific to that subpackage, e.g. the fitting GUI tests are held in the  [Perspectives/Fitting/UnitTesting](https://github.com/SasView/sasview/tree/main/src/sas/qtgui/Perspectives/Fitting/UnitTesting) directory. The main test runner, [GUITests.py](https://github.com/SasView/sasview/blob/main/src/sas/qtgui/GUITests.py), can accept a list of arguments to run specific tests or will run all tests if no argument is given.

**In order to run the GUI tests, sasview must be in your python path. To do this, run setup.py with the install argument, `python setup.py clean build install`**

To run all unit tests: `python src\sas\qtgui\GUITests.py`

To run a subset of tests: `python src\sas\qtgui\GUITests.py <suiteName1> ... <suitNameN>` where the `suiteName` is one of these options and any number of suites can be passed:

| **suiteName** | **Description of the tests** |
| ------------- | ---------------------------- |
| calculatorsSuite | Tests related to the Keissig, density, generic scattering, SLD, slit size, and resolution calculators. |
| mainSuite | Tests related to the main window, drop-down menus, data explorer, about box, and welcome panel. |
| fittingSuite | Tests related to the fitting perspective, including basic fits, constrained fits, and the interactions between pages. |
| plottingSuite | Tests related to 1D and 2D plots, including slicers and box sums, manipulations, and modifications made to the plots. |
| utilitiesSuite | Tests related to common GUI elements including the data model, model editor, file converter, and batch output windows. |
| corfuncPerspectiveSuite | Tests related to the corfunc perspective. |
| invariantPerspectiveSuite | Tests related to the invariant perspective. |
| inversionPerspectiveSuite | Tests related to the P(r) inversion perspective. |