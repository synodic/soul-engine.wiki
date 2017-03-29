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
- **effects**: Initializes all fiber_specific_ptrs if they haven't been initialized.

<br>

## FiberPriorities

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

