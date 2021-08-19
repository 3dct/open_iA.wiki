Here you can find info on some aspects of developing in the open\_iA framework.

## How to start contributing to open\_iA development

The easiest way to start developing with open\_iA is to write your own module.
First, make sure you have a [[working build environment set up for open\_iA|Building open_iA]].

It might also help to familiarize yourself with our [[Coding Guidelines]] and our [[Branching Strategy]].

For starting module development, we have the following tutorials available at the moment:
1. [[Developing a simple module]]
2. [[Developing a filter module]]

## API documentation

We use doxygen for documenting the classes; we provide an API documentation of code in the core libraries (residing in the subfolders of [the libs folder](https://github.com/3dct/open_iA/tree/develop/libs)) as well as the include-only stuff (in the [Toolkit folder](https://github.com/3dct/open_iA/tree/develop/Toolkit)) in our [API documentation](https://api.3dct.at).

## Automated testing

We are in the process of setting up automated GUI / command line tests.
These are specified inside the CMakeLists.txt files inside `IF(BUILD_TESTING)` blocks. Check for example `modules/Intensity/CMakeLists.txt`.
Command line filter tests should create their output in bin-folder/Testing/Temporary in .mhd/.raw format, then it will be automatically cleaned up (see test/Nightly\_Run.(bat|sh)).

## Code structure

At the core of open\_iA are several libraries providing basic functionality (located in the `libs` subfolder):
![open\_iA library details](images/dev-lib-structure-detail.png)

As noted above, open\_iA can be extended through modules; these modules (located in the `modules` subfolder),
as well as the graphical user interface executable (in the `gui` subfolder) and the command line executable
(in the `cmd` subfolder) build upon the functionality provided by the core libraries:
![open\_iA library details](images/dev-lib-structure.png)
