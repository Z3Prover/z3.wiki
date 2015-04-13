To build the *unstable* (work-in-progress) branch on OSX, Linux, and FreeBSD, we should use the following instructions:

* Retrieve the *unstable* branch using the command

`git clone https://github.com/Z3Prover/z3.git -b unstable`

This command will create a new *z3* subdirectory with the source code from the *unstable* branch.

* Create the Makefile and start the build using the commands

``
cd z3
python scripts/mk_make.py
cd build
make
``
