On Windows the ELL team have provided a nuget package containing OpenBlas binaries, but these binaries are for a limited number of Intel CPU's.  If you see the following error reported by cmake:

```
-- Processor family: ..., model: …
-- Unknown processor, disabling OpenBLAS
-- BLAS library not found
```

Then you have a CPU model that is not supported by the nuget package in `external\OpenBLASLibs.0.2.19.3`.  In this case you can build OpenBlas yourself and this will result in binaries that are compatible with your CPU.  The process is pretty simple:

1. git clone https://github.com/xianyi/OpenBLAS.git
2. git checkout v0.3.6
3. mkdir build && cd build
4. cmake -G "Visual Studio 15 2017 Win64" ..
5. cmake --build . --config Release -- /m:4 /verbosity:minimal
 
The build should only take a few minutes.  Now from an "Administrator" command prompt go to that same build folder and run this command to install the bits into `C:/Program Files/OpenBLAS/`

6. cmake --build . --config Release --target install

Now when you run "rebuild.cmd" in the ELL folder the ELL build will automatically find this version of OpenBlas and you should see this output from cmake:

```
-- Blas libraries: C:/Program Files/OpenBLAS/lib/openblas.lib
-- Blas linker flags:
-- Blas include directories:
-- Blas Vendor: OpenBLAS
-- Using BLAS include path: C:/Program Files/OpenBLAS/include
-- Using BLAS library: C:/Program Files/OpenBLAS/lib/openblas.lib
```

So ELL will now build and link with your version of OpenBlas.  Note that this is the "easy way" to build OpenBlas and the result is an OpenBlas that works, but it is not the fastest version of OpenBlas.  See the [OpenBlas GitHub readme](https://github.com/xianyi/OpenBLAS.git) for more information.