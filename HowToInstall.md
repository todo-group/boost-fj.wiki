# How to How to install Boost on K and FX10

* Download and extract boost source code
* Apply patch
* Build and install b2 and bjam

    ```
PREFIX=$HOME/boost
cd $HOME/build/boost_$BOOST_VERSION/tools/build
sh bootstrap.sh --with-toolset=intel-linux
./b2 --prefix=$PREFIX install
```