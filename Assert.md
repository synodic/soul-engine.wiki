# Table of Contents
1. [Description](#description)

2. [Sample Usage](#sample-usage)

3. [Public Methods](#public-methods)

# Description

A small custom namespace and methods to handle asserts. Calls will check for conditions, and if the assert fails it will send a fatal error to the logger, and exit.

Asserts are disabled by defining NDEBUG prior to including the assert header

# Sample Usage
```C++
    #include "Utility/assert.h"

    S_ASSERT_EQUALS(1,1);