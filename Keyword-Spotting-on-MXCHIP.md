You may have seen the [Keyword Spotting demo on Channel9](https://channel9.msdn.com/Shows/Internet-of-Things-Show/Running-AI-on-IoT-microcontroller-devices-with-ELL) running on the [Azure IOT devkit from MXCHIP](http://www.mxchip.com/az3166).  This page provides details on how that demo was done.

### About IoT DevKit

The [MXChip IoT DevKit](https://aka.ms/iot-devkit) (a.k.a. IoT DevKit) is an all-in-one Arduino compatible board with rich peripherals and sensors. You can develop for it using [Azure IoT Workbench ](https://aka.ms/azure-iot-workbench). And it comes with a growing [projects catalog](https://aka.ms/devkit/project-catalog) to guide you prototype Internet of Things (IoT) solutions that take advantage of Microsoft Azure services.

### What you need

* Finish the [Getting Started Guide](https://microsoft.github.io/azure-iot-developer-kit/docs/get-started/) to:
* Install ELL on your computer ([Windows](https://github.com/Microsoft/ELL/blob/master/INSTALL-Windows.md), [Ubuntu Linux](https://github.com/Microsoft/ELL/blob/master/INSTALL-Ubuntu.md), [macOS](https://github.com/Microsoft/ELL/blob/master/INSTALL-Mac.md)).

### Train or Download a Model

First you need to train a model and import that model using the ELL ONNX importer.  Fortunately all of this is completely described in this [Tutorial](https://microsoft.github.io/ELL/tutorials/Training-audio-keyword-spotter-with-pytorch/).  You could also just use one of the pre-trained models we already published to our [Speech Commands Model Gallery](https://microsoft.github.io/ELL/gallery/speech_commands_v0.01/).  A particularly good choice for the MXCHIP board is the [GRU 100 RunnerBean model](https://github.com/Microsoft/ELL-models/tree/master/models/speech_commands_v0.01/RunnerBean).

Now, this [second tutorial](https://microsoft.github.io/ELL/tutorials/Getting-started-with-audio-keyword-spotting-on-the-Raspberry-Pi/) takes you through the steps you need to follow to compile and run this model on your PC.  This shows how to download it, and compile it for your PC and "wrap" it in a python module so you can test it out.  For the MXCHIP, however, we do not use any of that python stuff, we just stick to raw C++.  But it doesn't hurt to get familiar with how the model works and make sure it all works on your PC first.  You can also use some of the python tools in the /tools/pythonlibs/audio folder to see what it is doing, and to find tune some of the voice activity detector properties using the vad_test.py script.

### Compile for MXCHIP

If you followed the above steps you should have to models downloaded into your new MXCHIP vscode project:
```
featurizer.ell
classifier.ell
```

Ok, now to compile for MXCHIP we use the ELL compiler.  You will find the ELL compiler in the build\bin folder, on windows it is in build\bin\release\compile.exe.  Create an environment variable called ELL_BUILD pointing to this location.
Now, because of limiations in how the Arduino-build process works, we need to generate Assembler code, and not object code (which is the ELL default output).  To produce Assembler code we have to get drop down to even lower level tools using the LLCM optimizer (opt) and compiler (llc).  On Linux these tools come with the apt package "llvm".  On Windows you will find them in the ELL external folder under `external\LLVMNativeWindowsLibs.x64.6.0.1\llvm-6.0\bin`.  So if you define a environment variable LLVM_TOOLS pointing to the location of opt and llc then you will be ready to do the following:

Compile the featurizer and classifier
```
%ELL_BUILD%\compile -imap featurizer.ell -cfn Filter -cmn mfcc --bitcode -od . --fuseLinearOps True --header --blas false --optimize true --target custom --numBits 32 --cpu cortex-m4 --triple armv6m-gnueabi --features +vfp4,+d16,+soft-float
%ELL_BUILD%\compile -imap classifier.ell -cfn Predict -cmn model --bitcode -od . --fuseLinearOps True --header --blas false --optimize true --target custom --numBits 32 --cpu cortex-m4 --triple armv6m-gnueabi --features +vfp4,+d16,+soft-float
```
You should now have a featurizer.S, and classifier.S file which is the ARM Cortex-M4 bitcode we can run on the MXCHIP board.  Bitcode is an LLVM compiler binary intermediate representation.  Next step is to optimize this bitcode using the LLVM opt tool:
```
%LLVM_TOOLS%\opt.exe featurizer.bc -o featurizer.opt.bc -O3
%LLVM_TOOLS%\opt.exe classifier.bc -o classifier.opt.bc -O3
```
And last step is to turn this into ARM Cortex-M4 assembler code using the llc compiler:
```
%LLVM_TOOLS%\\llc.exe featurizer.opt.bc -o featurizer.S -O3 -filetype=asm -mtriple=armv6m-gnueabi -mcpu=cortex-m4 -relocation-model=pic -float-abi=soft -mattr=+vfp4,+d16
%LLVM_TOOLS%\\llc.exe classifier.opt.bc -o classifier.S -O3 -filetype=asm -mtriple=armv6m-gnueabi -mcpu=cortex-m4 -relocation-model=pic -float-abi=soft -mattr=+vfp4,+d16
```
So how you should have the following files which you can include in your MXCHIP Azure IOT Workbench project:
```
featurizer.h
featurizer.S
classifier.h
classifier.S
```
The Arduino build system will automatically include the .S source code and compile it for you.



