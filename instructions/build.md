# LATEST BUILD INSTRUCTIONS #

* [Requirements](#requirements)
* [Conan](#conan)
* [Building ToolMap](#building-toolmap)
* [Build options](#build-options)
* [Debug build](#debug-build)
* [Unit tests](#unit-tests)
* [Working from an IDE](#working-from-an-ide)
* [Creating the installer](#creating-the-installer)
* [Sentry (crash reports)](#sentry)

Windows needs a few additional settings, see the [Windows instructions](windows.md).

## Requirements

* Git (the patch number of the version comes from the git history: don't use a shallow clone)
* CMake 3.15 or newer
* Python 3 and [pipx](https://pipx.pypa.io/), used to install Conan and the Sentry CLI
* A C++20 compiler (needed by GDAL). The compilers below are the ones used by the CI; with another one, more libraries may have to be built from sources:

| Platform | Compiler                         |
|----------|----------------------------------|
| macOS    | apple-clang 17 (arm64)           |
| Linux    | gcc 13 (Ubuntu 24.04)            |
| Windows  | msvc 194 (Visual Studio 2022)    |

## Conan

ToolMap needs **Conan 2** (Conan 1 isn't supported anymore). Install it in a clean virtualenv with pipx:

        python3 -m pip install --user pipx
        python3 -m pipx ensurepath
        pipx install "conan>=2,<3"

If Conan 1 was already installed with pipx, replace it:

        pipx install --force "conan>=2,<3"

Create the default profile and add the two registries containing the MariaDB embedded and wxPdfDocument packages. The other libraries (wxWidgets, GDAL...) come from ConanCenter. This is only needed once:

        conan profile detect
        conan remote add gitlab-mariadb https://gitlab.com/api/v4/projects/33334856/packages/conan
        conan remote add gitlab-wxpdfdocument https://gitlab.com/api/v4/projects/33297719/packages/conan

## Building ToolMap

By default, the build uploads the debug symbols to Sentry. Either [install and authenticate the Sentry CLI](#sentry) first, or [disable the upload](#disabling-the-upload).

All the commands are run **from the ToolMap source directory**. The build folder is created automatically and depends on the build type (`cmake-build-release`, `cmake-build-debug`, `cmake-build-relwithdebinfo`).

Install the required libraries with Conan:

        conan install . -s compiler.cppstd=gnu20 --build=missing --update

On Linux, add the following options to let Conan install the missing system packages:

        -c tools.system.package_manager:mode=install -c tools.system.package_manager:sudo=True

Build using the following command, with the **same** options (`-s` and `-o`) as `conan install`:

        conan build . -s compiler.cppstd=gnu20

Or use CMake directly:

        cmake -S . -B cmake-build-release -DCMAKE_TOOLCHAIN_FILE=cmake-build-release/conan/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
        cmake --build cmake-build-release --parallel

The binaries are in `cmake-build-release/bin`.

`conan install` must always be run before CMake: it generates the toolchain and copies the files needed at runtime (MariaDB messages, PROJ data, certificates, `crashpad_handler`...). Run it again when `conanfile.py` changes.

If a dependency fails to build with CMake 4 (*Compatibility with CMake < 3.5 has been removed*), define this environment variable before running `conan install`:

        export CMAKE_POLICY_VERSION_MINIMUM=3.5

## Build options

Options for `conan install` and `conan build`:

| Option                     | CMake equivalent   | Description                                                                 |
|----------------------------|--------------------|-----------------------------------------------------------------------------|
| -s compiler.cppstd=gnu20   | ---                | C++20, needed by GDAL (use `20` with Visual Studio)                         |
| -s "&:build_type=Debug"    | ---                | Build ToolMap in debug mode, see [Debug build](#debug-build)                |
| --build=missing            | ---                | Build the libraries without a prebuilt binary (`conan install` only)        |
| -o "&:unit_test=True"      | -DUSE_UNITTEST=ON  | Install the libraries for the unit tests and build them                     |
| -o "&:code_coverage=True"  | -DUSE_CODECOV=ON   | Code coverage with lcov (GCC only), also enables the unit tests             |

Keep the quotes: `&` is a special character for the shell. `&:` means that the option only applies to ToolMap and not to the libraries.

Options only available with CMake:

| Option                      | Default | Description                                                   |
|-----------------------------|---------|---------------------------------------------------------------|
| -DUSE_SENTRY_UPLOAD=OFF     | ON      | Don't upload the debug symbols to Sentry, see [Sentry](#sentry) |
| -DUSE_CODECOVERAGE_IDE=ON   | OFF     | Code coverage into the IDE                                    |
| -DWITH_TOOLBASVIEW=ON       | OFF     | Build ToolBasView along with ToolMap                          |
| -DUNIT_TESTING_PATH=...     | ---     | Use a local copy of the unit test data instead of downloading it |

## Debug build

Only ToolMap is built in debug mode, the libraries stay in release mode in order to use the prebuilt binaries:

        conan install . -s build_type=Release -s "&:build_type=Debug" -s compiler.cppstd=gnu20 --build=missing --update
        cmake -S . -B cmake-build-debug -DCMAKE_TOOLCHAIN_FILE=cmake-build-debug/conan/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Debug -DUSE_SENTRY_UPLOAD=OFF
        cmake --build cmake-build-debug --parallel

## Unit tests

Install the libraries with `-o "&:unit_test=True"`, then build with the same option (or with `-DUSE_UNITTEST=ON` when using CMake directly). The tests must be run from the `bin` directory:

        cd cmake-build-release/bin
        PROJ_LIB=$PWD ./UnitTests

Run only some of the tests:

        PROJ_LIB=$PWD ./UnitTests --gtest_filter="TestDatabaseTM.*"

## Working from an IDE

Run `conan install` first, then use CMake from the IDE instead of the `conan build` command. The IDE must use:

* the build folder created by Conan (`cmake-build-release` or `cmake-build-debug`)
* the toolchain file: `-DCMAKE_TOOLCHAIN_FILE=<build folder>/conan/conan_toolchain.cmake`

For [Zed](https://zed.dev), the tasks (configure, build, unit tests, run) and the debugger configurations are already defined in the `.zed` directory of ToolMap.

On macOS, run the following command to fix the bundle with the correct dynamic library path. This step isn't needed when building with `conan build`.

        cmake --install cmake-build-release

## Creating the installer

From the build folder:

        cpack -G DragNDrop      (macOS)
        cpack -G DEB            (Linux)

For Windows, see the [Windows instructions](windows.md).

## Sentry

ToolMap uses [Sentry](https://sentry.io) for the crash reports and the anonymous usage statistics (both can be disabled by the user in the preferences). To get readable crash reports, with function names and line numbers, the debug symbols of each distributed build must be uploaded to Sentry.

This is done automatically at the end of the build of the `ToolMap` target, using the Sentry command line tool. The symbols are sent to the `toolmap` project of the `toolmap` organization, together with the source code.

### Installing the command line tool

Version 4 or newer of the Sentry CLI is needed. The command is now called `sentry` instead of `sentry-cli`, but the name of the Python package is still `sentry-cli`:

        pipx install "sentry-cli>=4,<5"
        sentry --version

Don't install the Python package called `sentry`: it is the Sentry server.

Update from an older version:

        pipx upgrade sentry-cli

CMake searches for the `sentry` command during the configuration and stops with *Sentry CLI not found* if it is missing. After installing it, run the CMake configuration again.

### Authentication

        sentry auth login

The command displays a code and a URL. Open the URL in a browser, check that you are connected to Sentry with an account that has access to the `toolmap` organization, and approve the request. The credentials are stored on the computer, this is only needed once.

Check the account in use, and that it has access to the `toolmap` organization:

        sentry auth status
        sentry org list

### Changing account

Several accounts can be stored at the same time, for instance a personal one and the one used for ToolMap. The uploads need an account with access to the `toolmap` organization.

| Command                              | Description                                                    |
|--------------------------------------|----------------------------------------------------------------|
| `sentry auth list`                   | List the stored accounts, `*` is the active one                |
| `sentry auth whoami`                 | Display the active account                                     |
| `sentry auth login me@example.com`   | Add another account (the existing ones are kept)               |
| `sentry auth switch`                 | Choose the active account from a list                          |
| `sentry auth switch me@example.com`  | Change the active account directly                             |
| `sentry auth logout me@example.com`  | Remove an account (without email: the active one)              |
| `sentry auth logout all`             | Remove all the accounts                                        |

When adding an account, the browser must be connected to Sentry with **that** account: log out from Sentry in the browser first, or use a private window. When an email is given to `sentry auth login`, the login is refused if it is approved with another account.

### Authentication in the CI

GitHub Actions uses a token stored in the `SENTRY_AUTH_TOKEN` secret of the ToolMap repository. If the secret isn't available (forks, Dependabot), CMake displays a warning and the symbols aren't uploaded.

Never commit a token. On a workstation, the stored account has priority over `SENTRY_AUTH_TOKEN`; to use the token anyway, also define `SENTRY_FORCE_ENV_TOKEN=1`.

### Disabling the upload

The upload isn't useful for local development builds. Disable it when configuring with CMake (the Sentry CLI isn't needed in this case):

        cmake -S . -B cmake-build-release -DCMAKE_TOOLCHAIN_FILE=cmake-build-release/conan/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release -DUSE_SENTRY_UPLOAD=OFF

The choice is kept in the build folder until it is changed with `-DUSE_SENTRY_UPLOAD=ON` or the folder is deleted.

### Uploading manually

Display what would be uploaded, without sending anything:

        sentry debug-file upload --include-sources --no-upload cmake-build-release/bin

Upload the symbols:

        sentry debug-file upload --include-sources toolmap/toolmap cmake-build-release/bin

### Testing the crash reports

1. Check that *Send crash reports anonymously* is enabled in the ToolMap preferences.
2. Save your work, then use the menu *Help > Generate crash...*: ToolMap crashes immediately.
3. The report appears in the `toolmap` project on Sentry. Its environment is `production-` or `development-` (debug build) followed by the platform, for instance `production-macos`.
