Example: https://github.com/rene-fonseca/base/blob/master/notebooks/Translate.ipynb

Translation can be done via the global function ```translate``` which replaces the given literal or ```String``` with the translated text for the active translation.

```Translate``` returns a ```String``` which allows substitution using % syntax by calling default operator().

It it recommended that the message being translated is kept in ASCII-only.

```cpp
String get()
{
  return translate("Hi, my name is %1 %2")("John", "Doe");
}
```

Or for UTF-8 literal:
```cpp
String get()
{
  return translate(u8"Hi, my name is %1 %2")("John", "Doe");
}
```

Alternative request for translation:

```cpp
String get()
{
  return "Hi, my name is %1 %2"_translate("John", "Doe");
}
```
