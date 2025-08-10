

## notes on building the python interface

```
apt install python3-dev swig build-essential python3-venv
```

## set up rpi_ws281x as a submodule

not sure this is necessary, not actually understanding what it's about.  an alternative
is just to checkout rpi_ws281x from within the lihbrary module and mv it to lib


```
git submodule update --init --recursive   # pulls the C lib submodule

cd lib/library
git remote add myfork https://github.com/lehenbauer/rpi_ws281x.git
git fetch myfork
git checkout myfork/<your-branch>         # the branch with your changes
cd ..

rm -rf library/build library/dist library/*.egg-info
```

## build the C library

```
cd library/lib
mkdir build
cd build
cmake -D BUILD_SHARED=OFF -D BUILD_TEST=ON ..
make
sudo make install
```

## create a python environment and build the wheel

```

python3 -m venv buildenv
. buildenv/bin/activate
```

pip install -U pip wheel setuptools

Compile the python SWIG interface and link it to the C library.  If it all works, this will create a wheel file in the `dist` directory, which you can install with pip.

```
python3 setup.py bdist_wheel
```

## install the wheel into your favorite python venv

This will create a wheel file in the `dist` directory, which you can install with pip.

```
pip install dist/rpi_ws281x-*.whl
```

in your venv where you're exercising the software:

```
pip install --force-reinstall /full/path/to/dist/rpi_ws281x-*.whl
```

so like

```
pip install --force-reinstall ~/src/rpi-ws281x-python/library/dist/rpi_ws281x-5.0.0-cp311-cp311-linux_aarch64.whl
```

## dev workflow

this is if you are using the same venv to build and test/run the library

```
cd library/lib/build
make
sudo make install
cd ../..
python3 setup.py bdist_wheel
pip install --force-reinstall dist/rpi_ws281x-*.whl
```


