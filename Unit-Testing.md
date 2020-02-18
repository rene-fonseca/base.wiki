Example: https://github.com/rene-fonseca/base/blob/master/notebooks/UnitTest.ipynb

The Base framework (BASE) includes a built-in unit testing system. It is recommended that simple tests are included in builds to make it easy to validate your project. You can always ```#ifdef``` the test in release builds to reduce the footprint.

The unit testing is handled by the ```UnitTest``` class. The test results are output in JUnit format and works fine with common CI systems like *Azure DevOps*.

## Make a test

You should always consider to make a new test as you add a feature. A test implementation can look like this:

```cpp
#if defined(_COM_AZURE_DEV__BASE__TESTS) // USE A GLOBAL DEFINE TO EASILY AVOID TESTS IN RELEASE BUILDS

class TEST_CLASS(MyClass) : public UnitTest { // ALWAYS USE 'TEST_CLASS' FOR THE ACTUAL TEST CLASS
public:

  TEST_PRIORITY(500); // YOU CAN SET MANY FLAGS/ ON THE TEST TO CONTROL THE TEST EXECUTION
  TEST_PROJECT("myproject"); // YOU CAN PUT THE TEST INTO A PROJECT FOR EASY FILTERING

  void run() override // THE ENTRY FUNCTION OF THE TEST
  {
    TEST_DECLARE_HERE(A); // DECLARE HERE POINT WHICH MUST BE REACHED DURING EXECUTION
    TEST_DECLARE_NOT_HERE(B); // DECLARE HERE POINT WHICH MUST NOT BE REACHED DURING EXECUTION
    
    TEST_ASSERT(3 < 4); // SIMPLE TEST
    TEST_HERE(A); // TELL TEST THAT THIS POINT MUST BE REACHED DURING EXECUTION

    if (TEST_INLINE_ASSERT(4 < 5)) { // SIMPLE TEST INSIDE AN EXPRESSION
      // do something
    }

    TEST_PRINT("Hello, World!"); // JUST PRINT TO OUTPUT FOR TEST

    String value = "123";
    TEST_EQUAL(value, "123"); // TEST THAT EXPRESSION IS EQUAL TO GIVEN VALUE
                              // EXPRESSION IS AUTOMATICALLY PRINTED IF UNEQUAL

    try {
      MyClass* myObject = new MyClass();
    } catch (Exception& e) {
      TEST_NOT_HERE(B);
    }

    if (TEST_IS_DEFINED("mysymbol")) { // only run if symbol is defined -- see unittesting --define
      fout << "Hello, from test." << ENDL;
    }

    Array<String> as{"123"};
    TEST_EXCEPTION(as.getAt(as.getSize()), OutOfRange); // VERIFY THAT EXPRESSION GIVES EXCEPTION
  }
};

TEST_REGISTER(MyClass); // THIS REGISTERS THE TEST WITH THE UNIT TEST MANAGER

#endif
```

```TEST_REGISTER``` will register the test with minimal overhead and does specifically not do any memory allocations to avoid global initialization issues.

Note that all modules built on BASE will register their tests for global availability. This allows full testing of your entire project and can capture side effects of separate libraries. However, you can always filter the tests so you only see what is relevant to you (see ```TEST_PROJECT```).


## Running your tests

The BASE test suite includes a program ```unittesting``` to run the unit tests from the command line.

Run all tests and generate JUnit result:
```shell
./testsuite/unittesting --junit junit.xml
```

Run all tests matching the pattern:
```shell
./testsuite/unittesting "*MyClass*"
```

Lists all available tests:
```shell
./testsuite/unittesting --list
```

You can force output of passed tests with --verbose mode.
```console
$ ./testsuite/unittesting "*ArrayMap*" --verbose
===============================================================================
TEST base/collection/ArrayMap [1/1] (100%)
  Source: base/collection/ArrayMap.cpp
  PASSED: '(std::is_default_constructible<ArrayMap<String, String> >())' at line 31
  PASSED: '(std::is_copy_constructible<ArrayMap<String, String> >())' at line 32
  PASSED: '(std::is_copy_assignable<ArrayMap<String, String> >())' at line 33
  PASSED: '(std::is_move_constructible<ArrayMap<String, String> >())' at line 34
  PASSED: '(std::is_move_assignable<ArrayMap<String, String> >())' at line 35
  PASSED: 'm3.hasKey("2")' at line 42
  PASSED: 'c1' at line 50
  PASSED: 'c1.getSize() == 5' at line 51
  PASSED: 'c1.getValue("key3") == "value3"' at line 53
  PASSED: 'c1.hasKey("key2")' at line 67
  PASSED: 'c1.find("key2")' at line 68
  PASSED: '!c1' at line 77
  PASSED: 'ht2.getSize() == 1' at line 81
  PASSED: 'ht3.getSize() == 2' at line 83
  PASSED:14 FAILED:0 ELAPSED:0.129ms RUN:#1 USER:108ms SYSTEM:22ms

===============================================================================
TOTAL PASSED: 1/1
TOTAL PROCESSING TIME: 0.313867 ms
```

You can enable stack traces for failures:
```
$ ./testsuite/unittesting --stackTrace
```
![](https://user-images.githubusercontent.com/58829966/73359049-40590d80-42a0-11ea-9c48-870aaaccff39.png)

## CI integrations

The unit testing system has built-in support for *Azure DevOps* and *GitHub* at the time of writing. This means that you will get nice colorization using ANSI escape codes and that tests will include direct URLs to the test as well as the line of failure in the repo (this makes it fast to triage directly from the browser). Example Pipeline is available at https://dev.azure.com/renefonseca/base/_build?definitionId=2&_a=summary.

![](https://user-images.githubusercontent.com/58829966/73359893-228ca800-42a2-11ea-852b-005ea95d82e7.png)

You can force ANSI codes for *Azure DevOps* with a snippet like this:
```
variables:
  CLICOLOR_FORCE: 1
```

For *Azure DevOps* pipeline you would call the unit testing for Windows with a snippet similar to this:

```yaml
  - task: CmdLine@2
    displayName: 'Run tests'
    continueOnError: true
    inputs:
      script: |
        set PATH=%PATH%;$(System.DefaultWorkingDirectory)/build/Debug
        $(System.DefaultWorkingDirectory)/build/testsuite/Debug/unittesting --junit $(System.DefaultWorkingDirectory)/build/junit.xml
      workingDirectory: $(System.DefaultWorkingDirectory)/build
```

For *Azure DevOps* pipeline you would call the unit testing for macOS/GNU/Linux with a snippet similar to this:

```yaml
  - task: CmdLine@2
    displayName: 'Run tests'
    continueOnError: true
    inputs:
      script: |
        ./testsuite/unittesting --junit junit.xml
      workingDirectory: $(System.DefaultWorkingDirectory)/build
```

## Platforms

Some platforms like WASM / WebAssembly do not allow files to be written. So in this case we can tell unittesting to return the JUnit result over stdout/stderr by given using stdout or stderr as the path e.g. ```--junit stderr```.

A working *Azure DevOps* snippet could look like this:

```yaml
  - script: |
      PATH=$PATH:/wasmtime
      wasmtime ./testsuite/unittesting --env=CLICOLOR_FORCE=1 --env=AGENT_BUILDDIRECTORY= -- --junit stderr 2> junit.xml
    displayName: 'Run tests'
    continueOnError: true
    workingDirectory: $(Build.BinariesDirectory)
```

## Implemented tests

The available tests are listed here:

https://dev.azure.com/renefonseca/base/_search?action=contents&text=%22class%20TEST_CLASS%22&type=code&pageSize=25&filters=ProjectFilters%7Bbase%7D&result=DefaultCollection%2Fbase%2Fbase%2FGBmaster%2F

## Linking

When linking your code with a test, the linker may determine that a translation unit is unused and discard it. You can force the translation unit to be included by using ```_COM_AZURE_DEV__BASE__ADD_DEPENDENCY(MyTest)```.

## Reproducibility

It is important to be able to reproduce failures for easier diagnosing. If your tests have undesired side-effects (e.g. due to shared global state) these may cause other tests to fail depending on the execution order. So by default, the unit tests are run in a sorted order by priority first and then ID. You can still request tests to be run in random order once in a while:

```shell
./testsuite/unittesting --randomize
```

## Externals

Some tests may have dependencies on resources that are not reliably going to be available (e.g. cloud services). You can use ```TEST_EXTERNAL()``` to tag such tests - in which case these will not automatically be run. You have to explicitly request these to be run using the ```--externals``` option.

```shell
./testsuite/unittesting --externals
```

Some tests need to write files which can be put into a per test folder by using ```String UnitTest::makeFolder()```. You can change the default root folder using the ```--testFolder``` option.

## Defines

Sometimes it is desired to be able to control the behavior at execution time. E.g. for outputting extra info about the state of the test. You can use the ```--define``` option to send name-value pairs to the tests. Use the *=* as separator for name and value. E.g. ```--define name=value```.

```
if (TEST_IS_DEFINED("mysymbol")) { // only run if symbol is defined -- see unittesting --define
  fout << "Hello, from test." << ENDL;
}
```

E.g.
```shell
./testsuite/unittesting "*ObjectModel*" --define writeResults
```
