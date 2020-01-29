BASE uses ```FormatOutputStream``` for formatting of types to string stream similar to std C++ for ```std::cout``` and ```std::cerr```. But ```FormatOutputStream``` has some nice features and conventions over std C++. The corresponding stdout and stderr streams are called ```fout``` and ```ferr```, respectively. In general you just use these as you would use ```std::cout``` and ```std::cerr```. If you use both streams you can expect output buffer issues.

```cpp
void doit()
{
  fout << "Hello, World!" << ENDL;
}
```

You should consider adding your own formatting handler when adding new types. Many classes like containers just work automatically with ```FormatOutputStream``` which makes it easy to develop:

```cpp
void doit()
{
  Array<String> as{"First", "Second", "Third"};
  fout << "Values: " << as << ENDL;
}
```

For instance the Array class looks like this:

```cpp
template<class TYPE>
FormatOutputStream& operator<<(FormatOutputStream& stream, const Array<TYPE>& value)
{
  typename Array<TYPE>::ReadEnumerator enu = value.getReadEnumerator();
  stream << '[';
  while (enu.hasNext()) {
    stream << *enu.next();
    if (enu.hasNext()) {
      stream << ';';
    }
  }
  stream << ']';
  return stream;
}
```

Conventionally, string substitution and styles have been mixed together - e.g. ```printf(TRANSLATABLE("My test %10s"), buffer)```. But this can cause security issues. In particular, when the formatting is coming from a translated message. For BASE, substitution and and style are separate so the translation does not need to be concerned about the formatting/style:

```cpp
#define TRANSLATABLE(text) text

fout << Format::subst(
  TRANSLATABLE("The value is %1 = %2 = %3."),
    format() << 12345, format() << HEX << 12345, format() << ZEROPAD << setWidth(10) << 12345
  ) << ENDL;
```

```format()``` is just a shorthand for ```StringOutputStream``` which has an automatic flush and cast to ```String```. If you find yourself using a lot of formatting you can just make your own even shorter ```typedef StringOutputStream f;```.
