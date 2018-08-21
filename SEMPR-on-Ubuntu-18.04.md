# SEMPR on Ubuntu 18.04

based on [Issue #41](https://github.com/sempr-tk/sempr/issues/41) this page will provide a workaround to compile and run SEMPR on Ubuntu 18.04.

## Workaround
- Downgrade to [Xenia ODB Package](https://packages.ubuntu.com/de/xenial/odb)
  - ```wget http://de.archive.ubuntu.com/ubuntu/pool/universe/o/odb/odb_2.4.0-4build1_amd64.deb```
  - ```sudo dpkg -i odb_2.4.0-4build1_amd64.deb```
  - ```sudo apt-mark hold odb```
  - ```rm odb_2.4.0-4build1_amd64.deb```
- Install GCC5
  - ```sudo apt-get install gcc-5 g++-5```
- Set ODB GCC Plugin to GCC5
  - Add ```list(APPEND ODB_ARGS -x "${CMAKE_CXX_COMPILER}")``` to the ```UseODB.cmake``` (see [here](https://github.com/sempr-tk/sempr/commit/8802f37e5a9e8ac7eaa35eae768888ea2ca04d6a#diff-4ba18aeab10172a7e9d94df414e6ede7))
- Configure CMake for the GGC5 Compiler
  - ```cmake -DCMAKE_C_COMPILER=/usr/bin/gcc-5 -DCMAKE_CXX_COMPILER=/usr/bin/g++-5 ...```