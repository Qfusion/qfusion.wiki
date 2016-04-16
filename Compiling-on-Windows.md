# Install the tools
On Windows, the recommended tool for compiling Qfusion is [Microsoft Visual Studio](https://visualstudio.com/en-us/products/visual-studio-express-vs.aspx). Visual Studio 2015 is officially supported version, and precompiled library files for it are available in the repository. Express version is supported. Make sure you have checked "Windows XP Support for C++" when installing the IDE.

Once you have installed Visual Studio, you need to install [CMake 3.3.2] (https://cmake.org/files/v3.3/cmake-3.3.2-win32-x86.exe). Newer version may not work at all. [CMake 3.5.2] (https://cmake.org/files/v3.5/cmake-3.5.2-win32-x86.msi) is the recommended version.

# Generate the project
In CMake GUI, set the source code folder to the `source` folder in the repository, and the destination to an empty folder. The toolset option must be set to v140_xp for Windows XP support.

Then press Configure, select your Visual Studio version, choose "Use default native compilers", click Finish and then press Generate.

# Build the binaries
Open `qfusion.sln` in the destination folder in Visual Studio, select the configuration (Debug or Release) and press F7 to build.

After building, you can get the binaries in the `build` folder in `source`.