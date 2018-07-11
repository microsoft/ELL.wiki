ELL comes with a Python API so you can builds models, import models, save and load them, compile them for a target platform and test them all from Python.  The ELL Python package is not currently available in 'pip' or 'anaconda' for installation, instead when you build the ELL git repo, you will get the ELL Python package created by the build when you build the target `_ELL_python`.  This is done for you automatically if you use the "build.cmd" on Windows, or the "build.sh" script on Linux or MacOS.

But once built, how do you "install" it into your Python environment?  Well there are multiple ways and some folks prefer different ways of doing it, so we have not picked one way.  The actual ELL python package lives here in your build output folder:

```
~/build/interfaces/python/package
```

Installation options:

1. traditional Python package installation can by done from the above folder using the following:
   ```
   python setup.py install
   ```
   This will copy the ELL package to your site-packages folder in your Python environment.

2. running `conda develop .` in the `~/build/interfaces/python/package/ell` folder will tell Anaconda to install this path into your Anaconda environment.  This is a handy way to install ELL in a way that you can also rebuild it and automatically get the new bits included in your conda environment.  This is usually what the ELL developers do.

3. But if you have multiple versions of ELL on your machine this can become a problem unless you also have multiple Anaconda environments for each version.  So most of the ELL python scripts also look for an environment variable that points to the location of the ELL git repo.  So you can do something like this:
   ```    
   [Windows]
   set ELL_ROOT=d:\git\ell\ell

   [Linux]
   export ELL_ROOT=/mnt/d/git/ell/ELL
   ```
   If this folder contains a "build" folder then all our python scripts will be able to find the ELL python package that way without you doing any extra installation steps.