# Introduction

This guide aims at explaining the testing principles for the SCL validator CLI tool.
The tests covered in this document are automatically run by RiseClipse's CI pipeline, but this guide will show you how to run these tests locally and update them if needed.

# Requirements

To run the tests, you will need to have a local copy of the [riseclipse-validator-scl2003](https://github.com/riseclipse/riseclipse-validator-scl2003) repository.\
You will also need a working java installation, as the tests will run a `java -jar` command on the SCL validator fatjar.

Speaking of the SCL validator, you will need to have it built locally in order to run the tests.\
The resulting `RiseClipseValidatorSCL-*version*.jar` should be located in the `riseclipse-validator-scl2003/fr.centralesupelec.edf.riseclipse.iec61850.scl.validator/target` directory.

# Tests structure