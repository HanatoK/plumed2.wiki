Welcome to the plumed2 wiki!

This fork of PLUMED has eABF/DRR implementation.

**Requirements**

Boost::serialization and C++11 compiler

**Compiling instruction:**

After clone this repository, please cd to the plumed2 directory and run:

1. `autoconf`
2. `./configure --enable-boost_serialization --enable-modules=drr`
3. Modify your Makefile.conf and add `-lboost_serialization` in `DYNAMIC_LIBS=`
4. `make` and `sudo make install`

**Usage**

Run `make doc` and the usage is in `user-doc/html/_d_r_r.html`