# Headers

1. Use ```#pragma once``` to ensure single inclusion of header implementation.
2. Do NOT include headers not required. If a header is included by another header then do not include it explicitly.
3. Do NOT include third-party headers. With a few exceptions that cannot be avoided due to C++ standard requirements.

# Sources

A header should generally be accompanied with a corresponding source file to simplify diagnostic of compile errors.
