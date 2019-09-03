Here you can find info on some aspects of developing in the open\_iA framework.

## How to start contributing to open\_iA development

The easiest way to start developing with open\_iA is to write your own module.
First, make sure you have a [[working build environment set up for open_iA|Building open_iA]].

It might also help to familiarize yourself with our [[Coding Guidelines]] and our [[Branching Strategy]].

For starting module development, we have the following tutorials available at the moment:
1. [[Developing a simple module]]
2. [[Developing a filter module]]

## API documentation

We use doxygen for documenting the classes in the core library; see the [API documentation for release 2019.07](https://git.3dct.at/api/2019.07).

## Automated testing

We are in the process of setting up automated GUI / command line tests.
These are specified inside the CMakeLists.txt files inside `IF(BUILD_TESTING)` blocks. Check for example `modules/Intensity/CMakeLists.txt`.
Command line filter tests should create their output in bin-folder/Testing/Temporary in .mhd/.raw format, then it will be automatically cleaned up (see test/Nightly_Run.(bat|sh)).