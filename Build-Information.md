Perk Tutor can be built on Linux, Mac OS X, and Windows. The following instructions apply only to builds on Windows. If you successfully build the Perk Tutor on Linux or Mac OS X, please add the appropriate instructions here.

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

### Sequences
Build the Sequences extension for Slicer (https://www.slicer.org/wiki/Documentation/Nightly/Extensions/Sequences).

### Assumptions

* Build type (debug or release): ```<build-type>```
* PerkTutor source folder: ```<PerkTutorSource>```
* PerkTutor build folder: ```<PerkTutorBuild>```
* Slicer build folder (Slicer-build subfolder): ```<SlicerBuild>```
* Sequences build folder: ```<SequencesBuild>```

## Building Perk Tutor Extension

1. Clone this repository (PerkTutor/PerkTutor).
1. In CMake, select ```<PerkTutorSource>``` as the source folder and ```<PerkTutorBuild>``` as the destination folder, then configure and generate.
   * To select a Slicer build, add an entry ```Slicer_DIR``` of type ```PATH```, and set the value to ```<SlicerBuild>```.
   * To select a Sequences extension build, add an entry ```Sequences_DIR``` of type ```PATH```, and set the value to ```<SequencesBuild>```.
   * To build the experimental modules, check the ```PERKTUTOR_ENABLE_EXPERIMENTAL_MODULES``` option.
1. Start Visual Studio from the ```<SlicerBuild>``` folder, using the command ```Slicer.exe --VisualStudio``` in the Windows command prompt. 
1. Open the ```PerkTutor.sln``` file from the ```<PerkTutorBuild>``` folder in this instance of Visual Studio.
1. Build the ALL_BUILD in the PerkTutor solution file (this automatically clones the source code for all modules and compiles them).
1. To run, again start Visual Studio from the ```<SlicerBuild>``` folder, using the command ```Slicer.exe --VisualStudio``` in the Windows command prompt. 
1. Open the ```PerkTutor.sln``` file in the ```<PerkTutorBuild>``` folder in this instance of Visual Studio.
1. Run Slicer from Visual Studio, selecting ```<SlicerBuild>/bin/<build-type>/SlicerApp-real.exe``` as the executable.
1. Open the Application Settings menu (Edit->Application Setting->Modules) and choose the PerkTutor build folders for **both** the loadable modules and the scripted modules (```<PerkTutorBuild>/lib/Slicer-4.7/qt-loadable-modules/<build-type>``` and ```<PerkTutorBuild>/lib/Slicer-4.7/qt-scripted-modules```).
1. Re-run Slicer from Visual Studio.

## Testing Perk Tutor Extension

### From Visual Studio:

1. Build the ```RUN_TESTS``` project in the ```PerkTutor.sln``` solution in the ```<PerkTutorBuild>``` folder.
1. If any test fails, the build will return an error.

### From the command prompt:

1. Open a command prompt in the folder ```<PerkTutorBuild>```.
1. Execute the command: ```ctest -C <build-type> -D Experimental```.
1. Results will automatically appear on the Slicer dashboard. Alternatively, results can be found in the folder ```<PerkTutorBuild>/Testing``` under the appropriate timestamp.

## Debugging Perk Tutor Tests

1. Launch Visual Studio from the command prompt: ```<SlicerBuild>/Slicer.exe --VisualStudio --launcher-no-splash --launcher-additional-settings <PerkTutorBuild>/AdditionalLauncherSettings.ini <PerkTutorBuild>/PerkTutor.sln```
1. Find the project of the test you want to debug (e.g. ```qSlicerMODULE_NAMEModuleGenericCxxTests```).
1. Go to the project debugging properties (right-click -> Properties, then Configuration Properties / Debugging).
1. In Command Arguments, type the name of the test you want to run (e.g. ```qSlicerMODULE_NAMEModuleGenericTest```).
1. If the test takes arguments, enter the arguments after the test name in Command Arguments.
1. Set the project as the StartUp Project (right-click -> Set As StartUp Project).
1. Start debugging (F5).