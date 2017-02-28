#Table of Contents
1. [Description](#description)

2. [Sample Usage](#sample-usage)

3. [Public Methods](#public-methods)

4. [Private Methods](#private-methods)

# Description
A serializable hash table with strings for keys that can hold 8, 16, 32, and 64 bit integers, as well as floats and doubles as values.

# Sample Usage

## Example 1
```C++
#include "Utility/Settings.h"
#include <cstdint>

Settings::Set("a", std::int8_t(0));
std::int8_t a1 = Settings::Get("a", std::int8_t(1));
Settings::Write("b.ini");
Settings::Read("b.ini");
std::int8_t a2 = Settings::Get("a", std::int8_t(1));
```
Results in a1 = a2 = 0.


## Example 2
Assume "b.ini" already has "a" stored with the value 0.
```C++
#include "Utility/Settings.h"
#include <cstdint>

Settings::Read("b.ini");
std::int8_t a = Settings::Get("a", std::int8_t(1));
```
Results in a = 0.  Would result in a = 1 if "b.ini" did not have a value for "a" already stored.

# Public Methods

```C++
template<typename T>
T Get(const std::string & propertyName, T defaultValue)
```
**Requires:** None

**Params:**
- const std::string & **propertyName:** The property you are trying to retrieve
- T **defaultValue:** The value to return if propertyName hasn't been set already

**Effects:** None

**Returns:** If T is a [valid type](#description) and propertyName if it has already been set, returns the value associated with propertyName, and defaultValue otherwise.  

# Private Methods


<br> <br>
Note that Settings::Write(const std::string &) and a few other functions will not work until the updated settings is merged from branch Settings to master.  Expected in early March 2017.