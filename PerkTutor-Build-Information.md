The Perk Tutor can be built on Linux, Mac OS X, and Windows. The following instructions apply only to builds on Windows. If you successfully build the Perk Tutor on Linux or Mac OS X, please add the appropriate instructions here.

## Prerequisites

### Operating System
* Windows 7 (64-bit)
* Windows 8 (64-bit)
* Windows 10 (64-bit)

### Compiler
* Visual Studio 2008 Professional (X64 Compilers and Tools)
* Visual Studio 2013 Professional (X64 Compilers and Tools)

### Make
* CMake 3.3.1 (or newer)

### Slicer
Follow instructions on Slicer website (www.slicer.org) to build Slicer.

### Assumptions

* Build type (debug or release): ```<build-type>```
* PerkTutor source folder: ```<PerkTutorSource>```
* PerkTutor build folder: ```<PerkTutorBuild>```
* Slicer build folder (Slicer-build subfolder): ```<SlicerBuild>```

## Building PerkTutor Extension

1. Clone this repository (PerkTutor/PerkTutor).
1. In CMake, select ```<PerkTutorSource>``` as the source folder and ```<PerkTutorBuild>``` as the destination folder, then configure and generate.
  * To select a Slicer build, add an entry ```Slicer_DIR``` of type ```PATH```, and set the value to ```<SlicerBuild>```.
  * To build the experimental modules, check the ```PERKTUTOR_ENABLE_EXPERIMENTAL_MODULES``` option.
  * To use your own fork of a PerkTutor module's repository, change the ```PERKTUTOR_REPOSITORY_<module-name>_URL``` to the URL of your fork, change the ```PERKTUTOR_REPOSITORY_<module-name>_BRANCH``` to the name of your branch.
1. Start Visual Studio from the ```<SlicerBuild>``` folder, using the command ```Slicer.exe --VisualStudio``` in the Windows command prompt. 
1. Open the ```PerkTutor.sln``` file from the ```<PerkTutorBuild>``` folder in this instance of Visual Studio.
1. Build the ALL_BUILD in the PerkTutor solution file (this automatically clones the source code for all modules and compiles them).
1. To run, again start Visual Studio from the ```<SlicerBuild>``` folder, using the command ```Slicer.exe --VisualStudio``` in the Windows command prompt. 
1. Open the ```PerkTutor.sln``` file in the ```<PerkTutorBuild>/inner-build``` folder in this instance of Visual Studio.
1. Run Slicer from Visual Studio, selecting ```<SlicerBuild>/bin/<build-type>/SlicerApp-real.exe``` as the executable.
1. Open the Application Settings menu (Edit->Application Setting->Modules) and choose the PerkTutor build folders for **both** the loadable modules and the scripted modules (```<PerkTutorBuild>/inner-build/lib/Slicer-4.5/qt-loadable-modules/<build-type>``` and ```<PerkTutorBuild>/inner-build/lib/Slicer-4.5/qt-scripted-modules```).
1. Re-run Slicer from Visual Studio.

Note: Building and debugging modules individually is no longer recommended due to dependencies between the PerkTutor modules.

## Testing PerkTutor Extension

1. Build the ```RUN_TESTS``` project in the ```PerkTutor.sln``` solution in the ```<PerkTutorBuild>/inner-build``` folder.
1. Results will automatically appear on the [Slicer dashboard](http://slicer.cdash.org/index.php?project=Slicer4). Alternatively, results can be found in the folder ```<PerkTutorBuild>/inner-build/Testing``` under the appropriate timestamp.