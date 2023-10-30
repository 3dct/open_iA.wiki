Here you can find info on some aspects of developing in the open\_iA framework.

## How to start contributing to open\_iA development

The easiest way to start developing with open\_iA is to write your own module.
First, make sure you have a [[working build environment set up for open\_iA|Building open_iA]].

It might also help to familiarize yourself with our [[Coding Guidelines]] and our [[Branching Strategy]].

For starting module development, we have the following tutorials available at the moment:
1. [[Developing a simple module]]
2. [[Developing a filter module]]

## API documentation

We use doxygen for documenting the code we write; we provide an API documentation of code in the core libraries (residing in the subfolders of [the libs folder](https://github.com/3dct/open_iA/tree/develop/libs)) as well as the include-only stuff (in the [Toolkit folder](https://github.com/3dct/open_iA/tree/develop/Toolkit)) in our [API documentation](https://api.3dct.at).

## Automated testing

We are still in the process of setting up more automated testing:

- We use unit tests to ensure the workings of some of our basic helper classes, see the [CMakeLists.txt in the `test` folder](https://github.com/3dct/open_iA/blob/develop/test/CMakeLists.txt).

- A simple GUI test for whether open\_iA can open a file without crashing is specified in the [CMakeLists.txt in the `gui` folder](https://github.com/3dct/open_iA/blob/develop/gui/CMakeLists.txt#L45-L54).

- For testing specific filters, we have set up a few tests via command line, see the `if (openiA_TESTING_ENABLED)` block in [`modules/CommonImageFilters/enabled.cmake`](https://github.com/3dct/open_iA/blob/develop/modules/CommonImageFilters/enabled.cmake#L1-L8).

We are always looking to extend our automated tests, this is a great way to learn open\_iA's structure!

## Code structure

At the core of open\_iA are several libraries providing basic functionality (located in the `libs` subfolder):
![open\_iA library details](images/code-structure-libs.svg)

"Public" connections mean that the library exposes this dependency, i.e. all implementations from a dependency are also available for consumers of the connected library. A "private" link means that the library does not expose this dependency to its consumers.

As noted above, open\_iA can be extended through modules; these modules (located in the `modules` subfolder),
as well as the graphical user interface executable (in the `gui` subfolder) and the command line executable
(in the `cmd` subfolder) build upon the functionality provided by the core libraries:
![open\_iA library details](images/code-structure-overall.svg)

At this point, the `open_iA_cmd` executable still links to the `guibase` lib. We are in the process of refactoring code so that in the future it will only need to link to the `base` lib.

**Note:** What's described here has been changed in the past, and is subject to change in the future; we describe the structure of the current `develop` branch here. Other branches and old versions deviate from this structure; for example, before version 2021.08, there was only a single core library.