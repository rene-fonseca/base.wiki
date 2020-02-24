BASE works with *cling*.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/rene-fonseca/base/master?urlpath=lab)
[![](https://images.microbadger.com/badges/version/renefonseca/jupyter-cling.svg)](https://microbadger.com/images/renefonseca/jupyter-cling)

Example notebook:
https://github.com/rene-fonseca/base/blob/master/notebooks/Format.ipynb

You can get the notebooks by cloning the repo on the Jupyter instance. Open a shell and then run ```git clone https://github.com/rene-fonseca/base```. The notebooks will then be available in the *notebooks* folder.


Run release build by providing search folder for the library and the include files:
```shell
cling -std=c++11 -LRelease -I .
```

Run debug build by providing search folder for the library and the include files and setting/unsetting symbols:
```shell
cling -std=c++11 -LDebug -I . -U NDEBUG -D_COM_AZURE_DEV__BASE__DEBUG
```

When running and you need to check if you are in Debug or Release mode you can simply run ```sizeof(DynamicObject)```. 8 bytes will mean release and 16 will mean debug.

BASE includes a shorthand ```start()``` entry point when using *cling*. ```start()``` takes any number of string literals and passes them on to the std++ ```main()```. This will run the application with arguments set to just "cling".
```cpp
#include <testsuite/Array.cpp>
start()
```

Run unittesting:
```cpp
#include <testsuite/unittesting.cpp>
start()
```

Running from the command line:
```shell
cling -std=c++11 -LRelease -I . testsuite/unittesting.cpp 'start("--externals")'
```

Wishlist for *xeus* / *cling*:
1. #pragma to provide help/API URL per library for use with '?'. Alternative a manifest with info could be exported by the library. E.g.:
>#pragma add_api_url(namespace url convention)

>#pragma add_api_url(base https://rene-fonseca.github.io/base-api/ DOXYGEN)

2. #pragma for linking to online repo.
#pragma add_repo_url(namespace url)

3. #pragma to support jump to online code search for library:
https://dev.azure.com/renefonseca/base/_search?text=&type=code&pageSize=25&filters=Projects%7Bbase%7D&includeFacets=false

4. Add support for library search paths via environment variable CLING_LIBRARY_PATH similar to LD_LIBRARY_PATH.

5. Add support for include search paths via environment variable CLING_INCLUDE.

6. Add support for specific version for ```#pragma cling load("libbase" VERSION)```. Where VERSION could be a define in the header. Maybe also add a GUID that can be validated in the symbols to ensure library is actually for the desired project.

7. Would like to have support for a "fixed named" default symbol for the entry function so it doesn't have to be specified on the command line or needs to be set in the source files due to the name depending on the filename.

8. Not sure how to pass arguments from the command line to std main. Would expect something like ```cling -std=c++11 -LRelease -I . testsuite/unittesting.cpp -- --externals```. Which would call main(2, ["testsuite/unittesting.cpp", "--externals"]). Passing arguments using C++ code is not desired since it wont be compatible with shell scripts.

9. Need a proper way to detect xeus runtime to handle redirect to stdout/stderr. It is desired to avoid a specific xeus/cling build of the code. So detection should not give any runtime overhead. It would be best if we can detect cling at runtime using only existing POSIX API. E.g. if cling automatically set a unique environment variable(s) ```_XEUS_ENGINE=SOMEINFO _CLING_JIT=SOMEINFO```.
BASE detection is indirect via env "JPY_PARENT_PID" - see https://github.com/rene-fonseca/base/blob/2c26b902fe9b146a7bf2f9ff5947953799fcd893/base/Base.cpp#L116.
The redirection hook is done at https://github.com/rene-fonseca/base/blob/e0f48d3ae5ba865c2977ffa7a51257baebda3103/base/initialization.cpp#L392-L436. Note that this only works when the same libc++ shared lib is used for both projects. So to support redirection in general we would need an API exported by libxeus-cling to call which then writes. I would then use runtime dynamic linking for this API to keep the BASE library independent from cling. There still is an issue getting the handle to the shared library (since the version will change over time). Either we need to get the full path to the shared library via env or somehow we need the shared module handle - just a void* (ie. HMODULE/dlopen handle).

10. It would be nice to have a way to handle the entry function of some code. See use of APPLICATION_STUB macro. It different code with their own conflicting entry functions could be included without error it would be easier to demo. Maybe a special tag could be added in the relevant files that would allow running without knowing the name of the function.
BASE example: https://github.com/rene-fonseca/base/blob/master/testsuite/Array.cpp#L105

11. Would be nice if there was a way to define how to present custom types in cling without dependency on non-standard libs. This would allow code to be moved into cpp from header.
```[[cling::bundle]] std::map<std::string, std::string> cling_value2bundle(const MyType& value);```. It would be nice if it was possible to tell cling to use a template function to do the bundling for an entire namespace.
```#pragma cling get_bundle_representation(mynamespace somenamespace::myfunction)```. It would also be good to have a name specific to cling *mime_bundle_repr* - *cling_get_mime_bundle* since the function needs to be put into the same namespace as the type being converted. Maybe we could return the JSON code directly and avoid dependency on anything but a string value.
The main integration for BASE is available at https://github.com/rene-fonseca/base/blob/master/base/features.h#L262-L300

12. I would like a way to tell cling to use a *mime_bundle_repr* for an entire inheritance tree. This would allow me to say tag the main *Exception* class and get all inherited exceptions to use the *mime_bundle_repr* from *Exception*. That way I do not have to add one *mime_bundle_repr* for each exception. And I can avoid having derived projects to add these also for their own types.

13. How do we get cling to dump the *mime_bundle_repr* for a thrown type? `throw std::runtime_error("My message.")` works find but this doesn't work for non-std types. And *mime_bundle_repr* is currently not used for these throws. See https://github.com/rene-fonseca/base/blob/master/notebooks/Exception.ipynb.

14. It would be nice if Jupyter had enough information to autocomplete #include's. And maybe also C++ symbols at some point.
