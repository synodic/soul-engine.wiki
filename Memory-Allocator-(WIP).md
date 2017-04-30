# Description

Soul Engine uses a custom allocator for dynamically allocated objects in order to improve allocation and access times. The manager uses a linear allocation algorithm that keeps a pointer to the next available address in memory for the next allocation.