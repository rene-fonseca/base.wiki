Description of common implementation patterns.

## On demand initialization

Use the compiler to ensure MT-safety for on-demand initialization of global resources.

```cpp
Reference<Resource> create()
{
  Reference<Resource> resource = new Resource();
  // do something
  if (error case) {
    return nullptr;
  }
  return resource;
}

bool initialize()
{
  static Reference<Resource> resource = create(); // compiler will ensure MT-safety here
  return resource;
}
```
