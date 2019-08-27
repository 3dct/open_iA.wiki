The easiest way to start developing with open\_iA is to write your own module.
First, make sure you have a [[working build environment set up for open_iA|Building open_iA]].

It might also help to familiarize yourself with our [[Coding Guidelines]] and our [[Branching Strategy]].

For starting module development, we have the following tutorials available at the moment:
1. [[Developing a simple module]]
2. [[Developing a filter module]]

We are in the process of setting up automated GUI / command line tests. Command line filter tests should create their output in bin-folder/Testing/Temporary in .mhd/.raw format, then it will be automatically cleaned up.