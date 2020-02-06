This page is intended to give an overview of the status for the supported platforms. Platform generally refers to the combination of architecture, OS, and compiler.

## Testing

The best option is to have a pipeline running on the actual platform without simulation/emulation. However, both hardware and OSes are not readily available which does often require emulation for proper testing. The BASE pipeline uses Docker and QEMU for many platforms. Cross compiler is often used to at the minimum ensure that the code builds properly. It is not always possible to emulate the built binaries.

The relevant BASE Docker images are available at: https://hub.docker.com/repository/docker/renefonseca/. The images are built using scripts in various public GIT repos.

## Platforms

List of platforms tested.

OS                 | Arch     | Compiler| Status     | Comment
------------------ | -------- | ------- | ---------- | -------
Windows            | x86_64   | MSC     | Ok         | Runs continuously on pipeline
Windows            | x86      | MSC     | Ok         | Runs continuously on pipeline
Windows            | ARM32    | MSC     | Ok         | Runs continuously on pipeline but no testing
Windows            | ARM64    | MSC     | Ok         | Runs continuously on pipeline but no testing
Windows            | x86_64   | Clang   | Ok         | Runs daily on pipeline
Ubuntu 18.04       | x86_64   | GCC     | Ok         | Runs continuously on pipeline
Ubuntu 16.04       | x86_64   | GCC     | Ok         | Runs continuously on pipeline
Ubuntu             | ARM64    | GCC     | Ok         | Runs continuously on pipeline
Ubuntu             | PowerPC  | GCC     | Ok         | Runs continuously on pipeline
Ubuntu             | s390x    | GCC     | Ok         | Runs continuously on pipeline
Ubuntu             | SPARC64  | GCC     | Ok         | Runs continuously on pipeline
Ubuntu             | PA-RISC  | GCC     | Ok         | Runs continuously on pipeline
Ubuntu             | RISC-V32 | GCC     | Ok         | Runs daily on pipeline
Ubuntu             | RISC-V64 | GCC     | Ok         | Runs continuously on pipeline
CentOS 8           | x86_64   | GCC     | Ok         | Runs continuously on pipeline
Fedora             | x86_64   | GCC     | Ok         | Runs continuously on pipeline
macOS              | x86_64   | Clang   | Ok         | Runs continuously on pipeline
iOS                | ARM64    | Clang   | Ok         | Runs continuously on pipeline but no testing
WebAssembly WASI   | WASM32   | LLVM    | Ok         | Runs continuously on pipeline - Exceptions cause abort()
Debian 10          | x86_64   | GCC     | Ok         | Runs daily on pipeline
Ubuntu 19.10       | x86_64   | GCC     | Ok         | Runs daily on pipeline
Ubuntu 19.04       | x86_64   | GCC     | Ok         | Runs daily on pipeline
openSUSE           | x86_64   | GCC     | Ok         | Runs daily on pipeline
Amazon Linux 2     | x86_64   | GCC     | Ok         | Runs daily on pipeline - using newer cmake build
GCC 9              | x86_64   | GCC     | Ok         | Runs daily on pipeline
Emscripten         | WASM32   | LLVM    | Ok         | Runs daily on pipeline but no testing
FreeBSD 12.1       | x86_64   | GCC     | Ok         | Runs daily on pipeline but no testing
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
