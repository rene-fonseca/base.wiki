BASE supports many different architectures and OS'es.

It is generally easy to add support for new architectures, OS'es, and compilers.

## New architecture

The commonly required work consists of adding a new architecture symbol in ```<base/platforms/symbols.h>``` and set _COM_AZURE_DEV__BASE__ARCH in ```<base/configuration.h>```. Most code is implemented as architecture-independent. So generally you only need to check a few places like ```<base/concurrency/AtomicCounter.h>```. Just search for _COM_AZURE_DEV__BASE__ARCH to find relevant places to review.

## New OS

The commonly required work consists of adding a new OS symbol in ```<base/platforms/symbols.h>``` and set _COM_AZURE_DEV__BASE__OS in ```<base/configuration.h>```. And then you simply start adding special cases using   ```#if (_COM_AZURE_DEV__BASE__OS == _COM_AZURE_DEV__BASE__SOLARIS) ... #endif```. Some tweaking of ```CMakeLists.txt``` is likely also required. E.g. adding unique library dependencies.

## New compiler

Add a new compiler symbol in ```<base/platforms/symbols.h>```and set _COM_AZURE_DEV__BASE__COMPILER in ```<base/configuration.h>```. And then you simply start adding special cases using ```#if (_COM_AZURE_DEV__BASE__COMPILER == _COM_AZURE_DEV__BASE__COMPILER_LLVM) ... #endif```. Tweaking of ```CMakeLists.txt``` is likely required. E.g. for adding compiler flags to disable unique warnings that cannot easily be avoided.


You should always use the indirect defines ```_COM_AZURE_DEV__BASE__*``` over the defines provided by the compiler to make it easy to search through code.

## Automatic testing

When a new platform is added it is recommended that the platform is automatically tested in a build pipeline. It can be tricky to get a pipeline set up for all cases, though. You really need either hosting or a good emulator. Sometimes cross compiling without testing is all that is possible though.
