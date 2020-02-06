This page is intended to give an overview of the status for the supported platforms. Platform generally refers to the combination of architecture, OS, and compiler.

## Testing

The best option is to have a pipeline running on the actual platform without simulation/emulation. However, both hardware and OSes are not readily available which does often require emulation for proper testing. The BASE pipeline uses Docker and QEMU for many platforms. Cross compiler is often used to at the minimum ensure that the code builds properly. It is not always possible to emulate the built binaries.

The relevant BASE Docker images are available at: https://hub.docker.com/repository/docker/renefonseca/. The images are built using scripts in various public GIT repos.

## Platforms

List of platforms tested.

OS                 | Arch     | Compiler| Pipeline   | Notes
------------------ | -------- | ------- | ---------- | -------
Windows            | x86_64   | MSC     | [![Windows x64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows&label=Windows%20x64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Windows            | x86      | MSC     | [![Windows x86](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows_x86&label=Windows%20x86)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Windows            | ARM32    | MSC     | [![Windows ARM32](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows_arm32&label=Windows%20ARM32)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Windows            | ARM64    | MSC     | [![Windows ARM64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows_arm64&label=Windows%20ARM64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Windows            | x86_64   | Clang   | [![Windows Clang x64](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=windows_clang&label=Windows%20Clang%20x64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
Ubuntu 18.04       | x86_64   | GCC     | [![Ubuntu 18.04](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu18_04&label=Ubuntu%2018.04)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Ubuntu 16.04       | x86_64   | GCC     | [![Ubuntu 16.04](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu16_04&label=Ubuntu%2016.04)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Ubuntu             | ARM64    | GCC     | [![Ubuntu ARM64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_aarch64&label=Ubuntu%20ARM64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Ubuntu             | PowerPC  | GCC     | [![Ubuntu PowerPC64LE](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_powerpc64le&label=Ubuntu%20PowerPC64LE)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Ubuntu             | s390x    | GCC     | [![Ubuntu S390x](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_s390x&label=Ubuntu%20S390x)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Ubuntu             | SPARC64  | GCC     | [![Ubuntu SPARC64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_sparc64&label=Ubuntu%20SPARC64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Ubuntu             | PA-RISC  | GCC     | [![Ubuntu PA-RISC](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_hppa32&label=Ubuntu%20PA-RISC)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Ubuntu             | RISC-V32 | GCC     | [![Ubuntu RISC-V32](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=ubuntu_riscv32&label=Ubuntu%20RISC-V32)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
Ubuntu             | RISC-V64 | GCC     | [![Ubuntu RISC-V64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_riscv64&label=Ubuntu%20RISC-V64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
CentOS 8           | x86_64   | GCC     | [![CentOS 8](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=centos8&label=CentOS%208)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
Fedora             | x86_64   | GCC     | [![Fedora x64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=fedora_x64&label=Fedora%20x64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
macOS              | x86_64   | Clang   | [![macOS](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=macos&label=macOS)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
iOS                | ARM64    | Clang   | [![iOS](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ios&label=iOS)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master) | Without testing
WebAssembly WASI   | WASM32   | LLVM    | Ok         | [![wasm32](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=wasm32&label=WebAssembly%2032)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master) | Exceptions cause abort()
Debian 10          | x86_64   | GCC     | [![Debian](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=debian_x64&label=Debian)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
Ubuntu 19.10       | x86_64   | GCC     | [![Ubuntu 19.10](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=ubuntu19_10_x64&label=Ubuntu%2019.10)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
Ubuntu 19.04       | x86_64   | GCC     | [![Ubuntu 19.04](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=ubuntu19_04_x64&label=Ubuntu%2019.04)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
openSUSE           | x86_64   | GCC     | [![openSUSE](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=opensuse_x64&label=openSUSE)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
Amazon Linux 2     | x86_64   | GCC     | [![Amazon Linux](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=amazonlinux_x64&label=Amazon%20Linux)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master) | Requires newer cmake package
GCC 9              | x86_64   | GCC     | [![GCC 9](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=gcc9&label=GCC%209)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
Emscripten         | WASM32   | LLVM    |           | [![Emscripten](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=emcc&label=Emscripten)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
FreeBSD 12.1       | x86_64   | GCC     | [![FreeBSD x64](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=freebsd_x64&label=FreeBSD%2012.1)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master) | Without testing
RedHat 8.1         | x86_64   | GCC     | Ok         | Tested on 7 Dec 2019
FreeBSD 12.1       | x86_64   | Clang   | Ok         | Tested on 7 Dec 2019
OpenBSD 66         | x86_64   | GCC     | Ok         | Tested on 9 Dec 2019
Raspbian 10        | ARM32    | GCC     | Ok         | Tested on 9 Dec 2019
FreeRTOS           | N/A      | GCC     | Compiles   | Tested on 28 Jan 2020 - linking not done yet
Zephyr             | N/A      | GCC     | Compiles   | Tested on 30 Jan 2020 - linking not done yet
OpenSolaris 11     | x86_64   | GCC     | Ok         | Tested on 6 Dec 2019
OpenSolaris 11     | x86_64   | LLVM    | Pending    |
OpenSolaris 11     | x86_64   | Studio  | Pending    |
OpenSolaris 11     | SPARC64  |         | Pending    |
HP-UX 11i v2       | PA-RISC  |         | Pending    |
AIX 7.2            | PowerPC  |         | Pending    |
RHEL 8             | PowerPC  |         | Pending    |
