## Prerequisites

### Operating System
64-bit Windows 7, 64-bit Windows 8

### Compiler
Visual Studio 2008 Professional (X64 Compilers and Tools)

### Slicer 4
Follow instructions on Slicer website (www.slicer.org) to build Slicer 4

## Building PerkTutor Extension

1. Clone this repository (PerkTutor/PerkTutor).
1. Create debug and release folders (PerkTutor-Debug and PerkTutor-Release) for builds, outside source folder (PerkTutor).
1. Configure and generate in CMake. To select the Slicer 4 build, add an entry ```Slicer_DIR``` of type PATH, and set the value to the corresponding Slicer 4 build folder (Slicer-Debug/Slicer-build or Slicer-Release/Slicer-build).
  * To build the experimental modules, check the ```PERKTUTOR_ENABLE_EXPERIMENTAL_MODULES``` option.
  * To use your own fork of a PerkTutor module's repository, change the ```PERKTUTOR_REPOSITORY_<module-name>_URL``` to the URL of your fork
1. Start Visual Studio from the Slicer 4 build folder (Slicer-Debug/Slicer-build or Slicer-Release/Slicer-build) using the command ```Slicer.exe --VisualStudio``` in the Windows command prompt. Open the PerkTutor.sln file in this from the PerkTutor-Debug or PerkTutor-Release folder in this instance of Visual Studio.
1. Build the ALL_BUILD in the PerkTutor solution file. This automatically clones the source code for all modules and compiles them.
1. Start Slicer 4 (Slicer-Debug/Slicer-build/Slicer.exe or Slicer-Release/Slicer-build/Slicer.exe).
1. Click on the "Edit / Application Setting / Modules " menu.
1. Choose the PerkTutor build folders for both the loadable modules and the scripted modules (PerkTutor-Debug/inner-build/lib/Slicer-4.4/qt-loadable-modules/Debug and PerkTutor-Debug/inner-build/lib/Slicer-4.4/qt-scripted-modules or PerkTutor-Release/inner-build/lib/Slicer-4.4/qt-loadable-modules/Release and PerkTutor-Release/inner-build/lib/Slicer-4.4/qt-scripted-modules).
1. To debug, again start Visual Studio from the Slicer 4 build folder (Slicer-Debug/Slicer-build or Slicer-Release/Slicer-build) using the command ```Slicer.exe --VisualStudio``` in the Windows command prompt. Open the PerkTutor.sln file in the PerkTutor-Debug/inner-build or PerkTutor-Release/inner-build folder in this instance of Visual Studio.
1. Specify the executable to run from Visual Studio to be Slicer-Debug/Slicer-build/bin/Debug/SlicerApp-real.exe or Slicer-Release/Slicer-build/bin/Release/SlicerApp-real.exe.

Note: Building and debugging modules individually is no longer recommended due to dependencies between the PerkTutor modules.

## Testing PerkTutor Extension

1. Open a command prompt in the folder PerkTutor-Debug/inner-build or PerkTutor-Release/inner-build.
1. Execute the command: ```ctest -C Debug -D Experimental``` for Debug builds, or ```ctest -C Release -D Experimental``` for Release builds.
1. Results will automatically appear on the [Slicer dashboard](http://slicer.cdash.org/index.php?project=Slicer4). Alternatively, results can be found in the folder PerkTutor-Debug/inner-build/Testing or PerkTutor-Debug/inner-build/Testing under the appropriate timestamp.