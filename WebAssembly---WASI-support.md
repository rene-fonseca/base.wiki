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
