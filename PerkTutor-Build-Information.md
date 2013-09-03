## Prerequisites

### Operating System
64-bit Windows 7

### Compiler
Visual Studio 2008 Professional (X64 Compilers and Tools)

### Slicer 4
Follow instructions on Slicer website (www.slicer.org) to build Slicer 4

## Building PerkTutor Extension

1. Clone this repository (PerkTutor/PerkTutor).
1. Create debug and release folders (PerkTutor-Debug and PerkTutor-Release) for builds, outside source folder (PerkTutor).
1. Configre and generate in CMake. To select the Slicer 4 build, add an entry "Slicer_DIR" of type PATH, and set the value to the corresponding Slicer 4 build folder (Slicer-Debug/Slicer-build or Slicer-Release/Slicer-build).
1. Open the PerkTutor.sln file in the PerkTutor-Debug or PerkTutor-Release folder in Visual Studio.
1. Build the ALL_BUILD in the PerkTutor solution file. This automatically clones the source code for all modules and compiles them.
1. Start Slicer 4 (Slicer-Debug/Slicer-build/Slicer.exe or Slicer-Release/Slicer-build/Slicer.exe).
1. Click on the "Edit / Application Setting / Modules " menu.
1. Choose the PerkTutor build folder (PerkTutor-Debug/inner-build/lib/Slicer-4.2/qt-loadable-modules/Debug or PerkTutor-Release/inner-build/lib/Slicer-4.2/qt-loadable-modules/Release).
1. To debug, open the PerkTutor.sln file in the PerkTutor-Debug/inner-build or PerkTutor-Release/inner-build folder in Visual Studio.

## Debugging Individual Modules

1. Clone the repository of the module you wish to create (PerkTutor/ModuleName).
1. Create debug and release folders (ModuleName-Debug and ModuleName-Release) for builds, outside source folder (ModuleName).
1. Configre and generate in CMake. To select the Slicer 4 build, add an entry "Slicer_DIR" of type PATH, and set the value to the corresponding Slicer 4 build folder (Slicer-Debug/Slicer-build or Slicer-Release/Slicer-build)
1. Open the ModuleName.sln file in the ModuleName-Debug or ModuleName-Release folder in Visual Studio.
1. Build the ALL_BUILD in the ModuleName solution file.
1. Start Slicer 4 (Slicer-Debug/Slicer-build/Slicer.exe or Slicer-Release/Slicer-build/Slicer.exe).
1. Click on the "Edit / Application Setting / Modules " menu.
1. Choose the ModuleName build folder (ModuleName-Debug/lib/Slicer-4.2/qt-loadable-modules/Debug or ModuleName-Release/lib/Slicer-4.2/qt-loadable-modules/Release).
1. Edit module in Visual Studio.