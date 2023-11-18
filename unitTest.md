# unitTest in AstroPack/MAATv2 - Usage and tasks

The unitTest objective is to test existing code in order to make sure it is correct and operational after changes to other pieces of code were done.

## Instructions

We usually keep a unitTest function for each class or subpackage.
The unitTest of classes is always a static method of the class and it is kept in a separate file.
For example, the unitTest of some packages and classes:
```matlab
AstroCatalog.unitTest
celestial.coo.unitTest
```

When you write a unitTest:
* The unitTest function help should contain information about its nature - i.e., unitTest of celestial.coo
* Do not use message logging in unitTest
* The purpose of the unitTest function is to fail with some meaningful error if the unitTest failed and to return true if it was successful.
* The outcome of the unitTest should be deterministic (e.g., independent of a random number generator).
* The unitTest should not take long to run.
* The unitTest should test common and basic operations.
* Always test the uniTest in a linux OS - This is our default OS.

## Run All unitTest files

To run all unitTest functions use:
```matlab
R=tools.unitTester.testAll()
```


## Status of unitTest

In the following table, we keep notes on the status of unitTest functions.

