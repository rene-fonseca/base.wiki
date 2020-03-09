[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/rene-fonseca/base/master?urlpath=lab)
[![](https://images.microbadger.com/badges/version/renefonseca/jupyter-cling.svg)](https://microbadger.com/images/renefonseca/jupyter-cling)

Example notebook:
https://github.com/rene-fonseca/base/blob/master/notebooks/WebAssembly.ipynb

As WASI and wasmtime are extended we only need to remove the special cases marked in the code with "=_COM_AZURE_DEV__BASE__WASI".

All relevant places are listed here:
https://dev.azure.com/renefonseca/base/_search?text=%22%3D%20_COM_AZURE_DEV__BASE__WASI%22&type=code&pageSize=25&filters=ProjectFilters%7Bbase%7D&action=contents&result=DefaultCollection%2Fbase%2Fbase%2FGBmaster

## Exceptions

Exceptions are currently supported by WASI SDK / WebAssembly. But code will run fine as long as you do NOT hit a ```throw```.

For now you will get a message like this:
```
Throwing: Exception 'base::FileNotFound' was raised by 'base::File' with message 'Unable to open file.'.
UNSUPPORTED throw: __cxa_throw() - program will halt!
```

## Stack traces

Stack traces are currently not supported.

## Theading

WASI/wasmtime runs single threaded only for now.

## WebAssembly from shell

BASE includes a testsuite example called `wasm` to use WebAssembly from the shell. The tool allows you to run WASM and WAT directly.

The example automatically recognizes WASM and WAT formats. You can run an exported function with arguments like this:

```shell
./testsuite/Debug/wasm --run other/webassembly/add.wat add 123 234
```

You will get the result *357* printed.

You can also link WASM/WAT modules similar to how Windows DLL implementation works. The library binding validates function type automatically.

```shell
./testsuite/Debug/wasm --log --import math=other/webassembly/add.wat other/webassembly/start.wat _start
BIND TO EXPORT [1] math [i32] add(i32, i32)
2020-03-07T15:15:55.384110Z CALLBACK (i32: 31623=0x7b87) add(i32: 19281=0x4b51, i32: 12342=0x3036)
2020-03-07T15:15:55.384401Z CALL () _start()
```

You can view imports and exports for a module by:

```shell
./testsuite/Debug/wasm --dump other/webassembly/add.wat
IMPORTS:
  NONE
EXPORTS:
  [0] MEMORY SIZE=64 kB
  [1] FUNCTION [i32] add(i32, i32)
```

```shell
./testsuite/Debug/wasm --dump other/webassembly/start.wat 
IMPORTS:
  [0] [i32] math!add(i32, i32)
EXPORTS:
  [0] MEMORY SIZE=64 kB
  [1] FUNCTION [] _start()
  [2] FUNCTION [i32] _add(i32, i32)
```

## Profiling

The WebAssembly integration automatically supports the Profiler for any calls and callbacks. See https://github.com/rene-fonseca/base/wiki/Profiler.
