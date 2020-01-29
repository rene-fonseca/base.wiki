BASE supports many different architectures and OS'es.

It is generally easy to add support for both new architectures and OS'es.

## New architecture

The commonly required work consists of adding a new architecture symbol in ```<base/platforms/symbols.h>``` and set _COM_AZURE_DEV__BASE__ARCH in ```<base/platforms/configuration.h>```.

## New OS

The commonly required work consists of adding a new OS symbol in ```<base/platforms/symbols.h>``` and set _COM_AZURE_DEV__BASE__OS in ```<base/platforms/configuration.h>```. And then 
Some tweaking of ```CMakeLists.txt``` is likely also required. E.g. adding unique library dependencies.

## New compiler

Add a new compiler symbol in ```<base/platforms/symbols.h>```and set _COM_AZURE_DEV__BASE__COMPILER in ```<base/platforms/configuration.h>```. Tweaking of ```CMakeLists.txt``` is likely required. E.g. for adding compiler flags to disable unique warnings that cannot easily be avoided.


You should always use the indirect defines ```_COM_AZURE_DEV__BASE__*``` over the defines provided by the compiler to make it easy to search through code.
