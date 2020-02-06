BASE primarily uses the Reference automation object for handling reference counting. This is the recommended automation object to use for managing pointers. To use Reference with your own type the class MUST inherit from ReferenceCountedObject.

The benefit here is that we only need to manage a single pointer (i.e. we avoid a separate pointer to holding the ). This also reduces heap fragmentation.

It is supported and safe to convert a native pointer to a Reference at any time as long as there is at least one existing Reference holding the object. Just make sure to handle MT-safety when transferring ownership of objects between threads.

```Reference<TYPE>``` is so common that the ```R<TYPE>``` shorthand is available also.

```cpp
void helper(Reference<MyClass> value);

void MyClass::myMethod()
{
  helper(this); // ok if Reference to this is guaranteed
}
```

It is possible to add/remove references explicitly but this is not recommended. Exceptions and other failures might trigger leaks because a reference never got removed. However, one trick for global objects, that MUST never be destructed, is to increment the reference count once. You can use the automation class ```ReferencePreventDestruction``` to prevent destruction of the object in question when constructing referenced counted objects on the stack rather than the heap. Normally you should just construct objects on the heap - but there may be cases where this is not always desired.

```cpp
void helper(Reference<MyClass> object)
{
  // do something
}

void initialize()
{
  MyClass myObject;
  // reference count is 0
  ReferencePreventDestruction preventDestruction(myObject); // prevent destruction of object
  // reference count is 1

  // ReferenceCountedObject::ReferenceImpl(myObject).addReference(); // prevent destruction of object

  helper(&myObject); // reference count is 2 temporarily

  // reference count is 1
}
```
