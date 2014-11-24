## Is GIT installed on the JLab QCD Interactive Nodes?

A1: Yes. It is in /usr/bin/git on both qcd12kmi and qcdgpu. Be aware that other versions may exist.

## How Do I clone the master version of the repository?

A2: Typically you can clone software module module with the command:

``git clone --recursive git@github.com:JeffersonLab/chroma.git''

This should create a working directory called project in your current directory. This project directory contains a fully fledged clone of the directory on the github.com server, with all the history etc. 

### Example: Checking out the master version of chroma:

> git clone git://git.jlab.org/pub/lattice/usqcd/chroma.git
cd chroma
git submodule update --init --recursive
