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

Run all tests:
```shell
./testsuite/unittesting
```

Run all tests matching the pattern:
```shell
./testsuite/unittesting "*MyClass*"
```

ADD EXAMPLE OUTPUT
