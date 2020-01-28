These guidelines apply to the Base Framework implementation and not third-party projects.

# General

1. Regardless of these guidelines the implementation MUST still be as compatible with third-party code as possible. Common issue is #define's with single word in third-party headers which may need to be #undef'ed.
2. Do NOT use new[] and delete[]. Use Allocator or similar classes instead if array is required. It is easy to add delete[]/delete mismatches.
3. Use ```_throw/_rethrow``` instead of ```throw``` to allow runtime hook of thrown exceptions.
4. Only throw types derived from ```Exception```.

# Headers

1. Use ```#pragma once``` to ensure single inclusion of header implementation.
2. Do NOT include headers not required. If a header is included by another header then do not include it explicitly.
3. Do NOT include third-party headers. With a few exceptions that cannot be avoided due to C++ standard requirements.

# Sources

1. A header should generally be accompanied with a corresponding source file to simplify diagnostic of compile errors.
2. Add a unit test when a new feature is added.
