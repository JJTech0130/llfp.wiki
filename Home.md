# Welcome to the `llfp` wiki!

### This library is meant to control Lutron products with the LEAP protocol, for example **HomeWorks QS.**

### Installing
It can be installed as a .whl, by running the build.sh file, or by adding the files directly into your project's source directory.

### Structure
The llfp library is split into two parts. The first part is `leapjson` and provides the formatted json commands that need to be sent. The second (and main) part is `llfp` and it contains the main classes and their function defs.
The first class, bridge, defines the function need to control a bridge/proc. The second class, zone, defines how to interact with specific "zones", such as changing their color, brightness, etc. More classes for buttons, individual bulbs, etc. may be added.

### Using
The examples folder can provide some examples, as well as the python "help" command.

