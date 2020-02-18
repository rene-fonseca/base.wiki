[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/rene-fonseca/base/master?urlpath=lab/tree/notebooks/Format.ipynb)

Example: https://github.com/rene-fonseca/base/blob/master/notebooks/Format.ipynb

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
fout << Format::subst(
  translate("The value is %1 = %2 = %3."),
    format() << 12345, format() << HEX << 12345, format() << ZEROPAD << setWidth(10) << 12345
  ) << ENDL;
```

```format()``` is just a shorthand for ```StringOutputStream``` which has an automatic flush and cast to ```String```. If you find yourself using a lot of formatting you can just make your own even shorter ```typedef StringOutputStream f;```.

You can also use the ```String``` default operator to do substituion:
```cpp
void test()
{
  String a = String("%1")("My variable");
  String b = "%1"_s("My variable"); // _s suffix is shorthand to get String
}
```

```Format::subst()``` falls back to conversion to ```String``` via ```FormatOutputStream```. So you can substitute any type as long as you define the ```FormatOutputStream& operator<<(FormatOutputStream& stream, THETYPE)```.

```cpp
class MyClass {
public:
};
  
FormatOutputStream& operator<<(FormatOutputStream& stream, const MyClass& value)
{
  return stream << "MyClass";
}
 
void doit()
{
  fout << Format::subst("The value is '%1'.", MyClass()) << ENDL;
}
```

```Format::subst()``` has been implemented so it avoids use of temporary buffers for common cases. You can also use the equivalent % with Subst():

```cpp
void doit()
{
  fout << "Values %1 %2 %3 %4." %
    Subst(true, -123, Array<int>({1,-5,9,-11}), (String("=") * 64).native()) << ENDL;
  // native() call is just for illustration here - avoid this since it will be less efficient
}
```

## ANSI escape codes

BASE supports ANSI escape codes and will auto-detect is these are likely supported by the stdout/stderr handles. You can also check this your self using either:

```cpp
if (FileDescriptor::getStandardOutput().isTerminal()) {
  fout << setForeground(ANSIEscapeSequence::BLUE) << italic() << "My title" << normal() << ENDL;
}

if (FileDescriptor::getStandardError().isTerminal()) {
  ferr << setForeground(ANSIEscapeSequence::BLUE) << bold() << "My title" << normal() << ENDL;
}
```

BASE supports the CLICOLOR standard (see https://bixense.com/clicolors/). And can be used to get colors in your *Azure DevOps* build pipeline.

You can use the ```ANSIEscapeSequence``` class for easy access to the commonly supported features. Note that many features are not supported across terminals.

You can enable ANSI codes to the Windows legacy prompt. For now BASE will not auto-enable ANSI code in this case. You can enable ANSI codes by setting this Windows Registry key (https://github.com/rene-fonseca/base/blob/master/other/Enable%20ANSI%20codes%20for%20cmd.reg). If you use Windows a lot it is recommended that you switch to the new Windows Terminal app instead (https://github.com/microsoft/terminal).

![](https://user-images.githubusercontent.com/58829966/73609958-e4a9bf80-45d2-11ea-9487-402bb683b7d0.png)