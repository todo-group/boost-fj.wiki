# How to How to install Boost on K and FX10

* Download and extract boost source code
* Apply patch
* Build and install b2 and bjam

    ```
PREFIX=$HOME/boost
BOOST_VERSION=1_58_0
cd $HOME/build/boost_$BOOST_VERSION/tools/build
sh bootstrap.sh
./b2 --prefix=$PREFIX install
```

* Build and install Boost Library

    ```
cd $HOME/build/boost_$BOOST_VERSION
echo "using mpi : $(which mpiFCCpx) ;" > user-config.jam
env BOOST_BUILD_PATH=. $PREFIX/bin/b2 -d+2 --prefix=$PREFIX --layout=tagged --without-atomic --without-context --without-coroutine --without-log --without-math --without-python --without-thread --without-wave toolset=fccx stage
env BOOST_BUILD_PATH=. $PREFIX/bin/b2 -d+2 --prefix=$PREFIX --layout=tagged --without-atomic --without-context --without-coroutine --without-log --without-math --without-python --without-thread --without-wave toolset=fccx install
```