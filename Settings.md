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

These specification detail how users of SoulEngine will utilize the Settings functionality.

<br>

```C++
template<typename T>
T Get(const std::string & propertyName, T defaultValue)
```
**Requires:** Template parameter T must either be explicitly given or the type of defaultValue must exactly match the stored property.  For example if T is not specified and a float is stored under "a", then defaultValue must also be a float, and not a double.

**Params:**
- const std::string & **propertyName:** The property you are trying to retrieve
- T **defaultValue:** The value to return if propertyName hasn't been set already

**Effects:** None

**Returns:** If T is a [valid type](#description) and propertyName if it has already been set, returns the value associated with propertyName, and defaultValue otherwise.  

<br>

```C++
template<typename T>
bool Get(const std::string & propertyName, T defaultValue, T* propertyValue)
```
**Requires:** Template parameter T must either be explicitly given or the type of defaultValue must exactly match the stored property.  For example if T is not specified and a float is stored under "a", then defaultValue must also be a float, and not a double.

**Params:**
- const std::string & **propertyName:** The property you are trying to retrieve
- T **defaultValue:** The value to return if propertyName hasn't been set already
- T * **propertyValue** The pointer to store the value of the property in; if T is a [valid type](#description) and propertyName if it has already been set, returns the value associated with propertyName, and defaultValue otherwise.  

**Effects:** Stores either the property's value or the default value in propertyValue, as described above.

**Returns:** True if the property was retrieved, or false if defaultValue was assigned to the pointer.

# Private Methods

Please see the comments on private methods in [this header file](https://github.com/Behemyth/Soul-Engine/blob/master/Soul%20Engine/Source%20Files/Utility/Settings.h) for more information on private methods.  Note that these methods and associated classes are not truly private, rather they are wrapped in an internal namespace.  Nevertheless, they are only intended to be used in implementing the public methods, and are not intended for the direct use of developers using SoulEngine.


<br> <br>
Note that Settings::Write(const std::string &) and a few other functions will not work until the updated settings is merged from branch Settings to master.  The header file linked to above will be updated then as well.  Expected in early March 2017.