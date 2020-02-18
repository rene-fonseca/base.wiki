# The Base Framework

A framework for developing platform independent applications in C++.

Copyright (C) 2000-2020 by René Møller Fonseca <rene.m.fonseca+base@gmail.com>

Primary hosting at https://dev.azure.com/renefonseca/base

API documentation is available at https://rene-fonseca.github.io/base-api

## Status

[![Windows x64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows&label=Windows%20x64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Windows x86](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows_x86&label=Windows%20x86)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Windows ARM64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows_arm64&label=Windows%20ARM64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Windows ARM32](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=windows_arm32&label=Windows%20ARM32)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Windows Clang x64](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=windows_clang&label=Windows%20Clang%20x64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![Debian](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=debian_x64&label=Debian)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![Ubuntu 19.10](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=ubuntu19_10_x64&label=Ubuntu%2019.10)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![Ubuntu 19.04](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=ubuntu19_04_x64&label=Ubuntu%2019.04)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![Ubuntu 18.04](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu18_04&label=Ubuntu%2018.04)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Ubuntu 16.04](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu16_04&label=Ubuntu%2016.04)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Centos 8](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=centos8&label=Centos%208)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Fedora x64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=fedora_x64&label=Fedora%20x64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![macOS](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=macos&label=macOS)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![iOS](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ios&label=iOS)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Ubuntu ARM64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_aarch64&label=Ubuntu%20ARM64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Ubuntu PowerPC64LE](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_powerpc64le&label=Ubuntu%20PowerPC64LE)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Ubuntu S390x](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_s390x&label=Ubuntu%20S390x)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Ubuntu SPARC64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_sparc64&label=Ubuntu%20SPARC64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Ubuntu RISC-V32](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=ubuntu_riscv32&label=Ubuntu%20RISC-V32)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![Ubuntu RISC-V64](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_riscv64&label=Ubuntu%20RISC-V64)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![Ubuntu PA-RISC](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=ubuntu_hppa32&label=Ubuntu%20PA-RISC)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
[![openSUSE](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=opensuse_x64&label=openSUSE)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![Amazon Linux](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=amazonlinux_x64&label=Amazon%20Linux)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![GCC 9](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=gcc9&label=GCC%209%20C%2B%2B11)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![GCC 9](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=gcc9_cpp14&label=GCC%209%20C%2B%2B14)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![GCC 9](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=gcc9_cpp17&label=GCC%209%20C%2B%2B17)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![GCC 9](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=gcc9_cpp2a&label=GCC%209%20C%2B%2B2a)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![FreeBSD x64](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=freebsd_x64&label=FreeBSD%2012.1)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![Emscripten](https://dev.azure.com/renefonseca/base/_apis/build/status/base%20daily?branchName=master&jobName=emcc&label=Emscripten)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=7&branchName=master)
[![wasm32](https://dev.azure.com/renefonseca/base/_apis/build/status/rene-fonseca.base?branchName=master&jobName=wasm32&label=WebAssembly%2032)](https://dev.azure.com/renefonseca/base/_build/latest?definitionId=5&branchName=master)
