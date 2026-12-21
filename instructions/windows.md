# Windows Instructions

Read the [build instructions](build.md) first: installation of Conan 2, registries and [Sentry CLI](build.md#sentry). This page only describes what is different on Windows.

MariaDB and wxWidgets don't have to be built manually anymore, `conan install` is enough.

## Requirements

* Visual Studio 2022 with the *Desktop development with C++* workload and the ATL component (v143 toolset)
* [WiX Toolset v3](https://github.com/wixtoolset/wix3/releases), only for creating the installer

Run the commands from **Git Bash**: PowerShell splits the `-DCMAKE_TOOLCHAIN_FILE=...` argument at the dot.

## Build

ToolMap is built in `RelWithDebInfo`, in order to get the `.pdb` file needed by the crash reports. The libraries are used in `Release`.

Install the required libraries, from the ToolMap source directory:

        export CMAKE_POLICY_VERSION_MINIMUM=3.5
        conan install . -s build_type=Release -s "&:build_type=RelWithDebInfo" -s compiler.cppstd=20 -s:a compiler.version=194 --build=missing --update

Configure and build:

        cmake -S . -B cmake-build-relwithdebinfo -G "Visual Studio 17 2022" -T v143 -DCMAKE_TOOLCHAIN_FILE=cmake-build-relwithdebinfo/conan/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo
        cmake --build cmake-build-relwithdebinfo --config RelWithDebInfo

Add `-DUSE_SENTRY_UPLOAD=OFF` to the first command if the debug symbols must not be uploaded to Sentry.

## Unit tests

Add `-o "&:unit_test=True"` to `conan install` and `-DUSE_UNITTEST=ON` to the CMake configuration, then:

        export PROJ_LIB="$(cygpath -m "$PWD")/cmake-build-relwithdebinfo/share/proj"
        cd cmake-build-relwithdebinfo/bin
        ./UnitTests.exe

## Creating the installer

        cd cmake-build-relwithdebinfo
        cpack -C RelWithDebInfo -G ZIP
        cpack -C RelWithDebInfo -G WIX

If Chocolatey is installed, check that `cpack` is the one from CMake: Chocolatey also provides a command with this name.

## Visual Studio 2026

The ConanCenter binaries are built with msvc 194. With Visual Studio 2026, install the v143 toolset and its ATL component, add the following line to the `global.conf` file (in the directory displayed by `conan config home`) and use the `Visual Studio 18 2026` generator (CMake 4.2 or newer):

        tools.microsoft.msbuild:vs_version=18
