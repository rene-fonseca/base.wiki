Description of common implementation patterns.

## On demand initialization

Use the compiler to ensure MT-safety for on-demand initialization of global resources.

```cpp
Reference<Resource> create()
{
  Reference<Resource> resource = new Resource();
  // do something
  if (gotError) {
    return nullptr;
  }
  return resource;
}

Reference<Resource> getResource()
{
  static Reference<Resource> resource = create(); // compiler will ensure MT-safety here
  return resource;
}
```

ATTENTION: You should ensure that globals do not have cyclic dependencies. This can cause a runtime crash or deadlock.
