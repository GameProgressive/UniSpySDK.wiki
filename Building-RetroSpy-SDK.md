**NOTE:** We discourage using any other project with the exception of CMake. Visual Studio, Makefile, XCode projects will be dropped down as soon as direct replacements where found. See the issue page for more information.

## CMake (Windows, MacOSX, Linux)
The project can be builded as a usual CMake project.

### CMake options
| Option name | Description | Default value |
| ----------- |-----------: | ------------: |
| RS_BUILD_TESTS | Build the testes along with the SDK | OFF |
| RS_FORCE_WINSOCK1 | Forces the usage of Windows Socket 1 even on Win32 apps (Windows only) | OFF |
| RS_HTTPLOG | Enable HTTP SDK extended logging | OFF |
| RS_OPENSSL | Use OpenSSL for providing SSL/TLS support under the HTTP SDK | ON |
| GSI_UNICODE | Build an Unicode (utf16) supported build | OFF |
| RS_SERVER_NAME | Change the domain that the SDK will connect to | gamespy.com |

### Dependencies for MacOSX:
- XCode
- OpenSSL (brew update, brew install openssl, brew link openssl --force)
- PThread

### Dependencies for Linux:
- C/C++ compiler (Gcc, CLang, ...)
- PThread
- OpenSSL
- GNU Make

### Dependencies for Windows:
- Microsoft Visual Studio (Any version)
- OpenSSL for Win32 (or Win64 if you are building a x64 binary)

## Nintendo Wii (Revolution)
**NOTE:** Only the official SDK is supported (RVL_SDK with CodeWarrior)

Requirements:
- CodeWarrior for Wii (activated version)
- Revolution SDK
- RevoEX SDK
- Cygwin (Only for Windows)
- GNU Make tool (On CygWin in can be installed by the cygwin setup program)

Please set the following environment variables:

`CWFOLDER_RVL`: point the root of CodeWarrior for Wii path

`REVOLUTION_SDK_ROOT`: point the root of Revolution SDK path

`REVOLUTION_EXT_ROOT`: point the root of RevoEX SDK path


Type the following command to build:
`(mingw32-)make -f revolution.mak`

### Make variables:https://github.com/GameProgressive/RetroSpySDK
`BUILD_TYPE`: Set it to "Debug" in order to build debug binaries

## Nintendo DS (Nitro)
**NOTE:** Only the official SDK is supported (RVL_SDK with CodeWarrior)

Requirements:
- CodeWarrior for Wii (activated version)
- Revolution SDK
- RevoEX SDK
- Cygwin (Only for Windows)
- GNU Make tool (On CygWin in can be installed by the cygwin setup program)

Please set the following environment variables:

`CWFOLDER_NITRO`: point the root of CodeWarrior for Wii path

`REVOLUTION_SDK_ROOT`: point the root of Revolution SDK path

`REVOLUTION_EXT_ROOT`: point the root of RevoEX SDK path


Type the following command to build:
`(mingw32-)make -f nitro.mak`

### Make variables: https://github.com/GameProgressive/RetroSpySDK
`BUILD_TYPE`: Set it to "Debug" in order to build debug binaries
