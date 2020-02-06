## Exceptions

BASE has its own Exception class set which you should use to get the best experience. In particular you should use _throw ad _rethrow respectively instead of the throw keyword. _throw and _rethrow will automatically collect type information and stack trace to make it easier to diagnose issues. You can still throw non-BASE exceptions (e.g. when using third-party libraries) but this will not provide the same insights.

```cpp
try {
  Integer integer("1234");
  if ((integer < 0) || (integer > 0xffff)) {
    _throw OutOfRange("Port is out of range.");
  }
  port = integer;
} catch (InvalidFormat&) {
}
```

You should always throw exceptions by value. And you should catch the exceptions by mutable reference (i.e. ```catch (Exception&)``` instead of ```catch (const Exception&)``` and ```catch (Exception)``` to avoid compiler issues.

## Stack Traces

BASE supports stack traces using the *StackFrame* class. You can customize the output style using ```StackFrame::toStream()```. When the stack trace is initialized only the stack frame addresses are collected. Only once the stack trace is formatted will the symbols be resolved.

![](https://user-images.githubusercontent.com/58829966/73550813-91563680-4445-11ea-98d6-8f5e34071287.png)


## Asserts

You can use ```BASSERT``` and ```ÌNLINE_ASSERT``` to validate runtime conditions. The asserts are not checked in release builds by default. ```BASSERT``` will NOT preserve the expression being checked and ```ÌNLINE_ASSERT``` will preserve the expression.

```cpp
BASSERT((3 < 4) && !"This is my description"); // no code will be kept in release builds

if (INLINE_ASSERT(3 < 4)) { // expression will always be kept
                            // but code for validation will be included in release builds
}

INLINE_ASSERT(getStatus() == 0); // getStatus() will be called in release builds
```

## Profiler

BASE includes its own profiling feature. See the page Profiler.

## Instance counting

The can manually track leaks and similar using the ```InstanceCounter``` class. This provides automatic MT-safe per class tracking.

```cpp
class MyObject : public InstanceCounter<MyObject> {
public:
};

void run()
{
  MyObject o1;
  MemorySize instances = getInstanceCount<MyObject>(); // 1
  MyObject o2;
  instances = getInstanceCount<MyObject>(); // 2
  instances = getInstanceDestructionCount<MyObject>(); // 0
  instances = getInstanceCountFor(o2);
  instances = getInstanceDestructionCountFor(o2);
  instances = getInstanceDestructionCount<MyObject>();
}
```
