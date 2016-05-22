# Developer

This page intends to give support on most basic stuff related to _Melo_.

## Build system

_Melo_ uses Autotools as build system. In order to generate the _configure_ and _Makefile_ files, a script named _autopen.sh_ is provided in root tree of the git repository.

When starting from a clean setup, you need to run the following basic steps in order to checkout and compile _Melo_:

    git clone https://github.com/dillya/melo.git
    cd melo
    ./autogen.sh
    ./configure
    make