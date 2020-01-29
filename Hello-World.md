Your first program:

```cpp
#include <base/Application.h>
#include <base/string/FormatOutputStream.h>

using namespace com::azure::dev::base;

class HelloWorldApplication : public Application {
public:

  HelloWorldApplication()
    : Application("hello")
  {
  }

  void main()
  {
    fout << "Hello, World!" << ENDL;
  }
};

APPLICATION_STUB(HelloWorldApplication);
```

Build with *cmake*:
```shell
cmake . 
```

Run program:
```shell
./hello
```
