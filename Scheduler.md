# Table of Contents
1. [Description](#description)

2. [Sample Usage](#sample-usage)

3. [Public Methods](#public-methods)

     1. [Fiber Priorities](#fiberpriorities)

4. [Enumeration Types](#enumeration-types)

# Description
A lightweight fiber implementation used to efficiently execute many tasks in parallel.  This provides a better alternative to threads.

# Sample Usage

```C++
#include "Multithreading/Scheduler.h"

```

# Public Methods 

```C++
void InitPointers();
```
**Effects**: Initializes all fiber_specific_ptrs if they haven't been initialized.

<br>

## FiberPriorities
**Description:** Property class for the custom scheduler.

**Notes:** Has public inheritance from boost::fibers::fiber_properties.

<br>

```C++
FiberProperties(boost::fibers::context * context)
```
**Params:**
 - boost::fibers::context* **context**: context to initialize superclass

**Effects:** Creates a new FiberPriorities object.

**Returns:** The new FiberPriorities object.

<br>

```C++
int GetPriority() const;
```

**Returns:** The priority of the fiber.

<br>

```C++
bool RunOnMain() const;
```

**Returns:** Whether or not the fiber should run on main.

<br>

```C++
void SetPriority(int p, bool m);
```
**Params:**
- int **p**: The new priority of the fiber.
- bool **m**: Whether the fiber should now run on main

**Effects:** Shares changes is one or both parameters do not match current values (via notify() ).

<br>

# Enumeration Types

```C++
enum FiberPolicy { LAUNCH_IMMEDIATE, LAUNCH_CONTINUE };
```
- **LAUNCH_IMMEDIATE**: Run the fiber immediatly with no context switch.
Use Case: You will execute 100 tasks and will wait till they complete.
- **LAUNCH_CONTINUE**: Keep the current context and add the fiber to the queue.
Use Case: You want to process other things while this function gets executed elsewhere.

<br>

```C++
enum FiberPriority { FIBER_HIGH, FIBER_LOW };
```
- **FIBER_HIGH**: A high priority task.
- **FIBER_LOW**: A comparatively low priority task.

