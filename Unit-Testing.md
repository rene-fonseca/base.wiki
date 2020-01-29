The Base framework (BASE) includes a built-in unit testing system. It is recommended that simple tests are included in builds to make it easy to validate your project. You can always ```#ifdef``` the test in release builds to reduce the footprint.

The unit testing is handled by the ```UnitTest``` class. The test results are output in JUnit format and works fine with common CI systems like *Azure DevOps*.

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

    Array<String> a{"123"};
    TEST_EXCEPTION(as.getAt(as.getSize()), OutOfRange); // VERIFY THAT EXPRESSION GIVES EXCEPTION
  }
};

TEST_REGISTER(MyClass); // THIS REGISTERS THE TEST WITH THE UNIT TEST MANAGER

#endif
```

```TEST_REGISTER``` will register the test with minimal overhead and does specifically not do any memory allocations to avoid global initialization issues.

Note that all modules built on BASE will register their tests for global availability. This allows full testing of your entire project and can capture side effects of separate libraries. However, you can always filter the tests so you only see what is relevant to you (see ```TEST_PROJECT```).

The BASE test suite includes a program ```unittesting``` to run the unit tests from the command line.

Run all tests and generate JUnit result:
```shell
./testsuite/unittesting --junit junit.xml
```

Run all tests matching the pattern:
```shell
./testsuite/unittesting "*MyClass*"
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
$ ./testsuite/unittesting "*ArrayMap*" --stackTrace
===============================================================================
TEST base/collection/ArrayMap [1/1] (100%)
  Source: base/collection/ArrayMap.cpp
  FAILED: 'ht2.getSize() == 99999999' at line 81
Stack trace: THREAD=Test base/collection/ArrayMap [ID=1]
  0: 0x000101c28980+0ce2 libbase.0.9.dylib!base::_TEST_ArrayMap::run()
  1: 0x000101bb44a0+0183 libbase.0.9.dylib!base::UnitTest::runImpl()
  2: 0x000101bba1e0+002f libbase.0.9.dylib!base::UnitTestManager::runTest(base::Reference<base::UnitTest>)
  3: 0x000101bc0cf0+00df libbase.0.9.dylib!base::TestingThread::run()
  4: 0x000101dc50f0+00be libbase.0.9.dylib!base::Thread::entry(base::Thread*)
  5: 0x7fff6d77bdd1+0094 libsystem_pthread.dylib!_pthread_start
  PASSED:13 FAILED:1 ELAPSED:3.173ms RUN:#1

===============================================================================
TOTAL PASSED: 0/1
TOTAL PROCESSING TIME: 2.355396 ms
FAILED TESTS: [base/collection/ArrayMap]
```

![](https://user-images.githubusercontent.com/58829966/73359049-40590d80-42a0-11ea-9c48-870aaaccff39.png)
