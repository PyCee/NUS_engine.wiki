NUS_engine is a 3d game engine

---
[Installation](Installation)
---
# Usage
## Compiler
Link libNUS_engine.a in the compiler
To enable specific systems (none enabled by default):

    /* Enables use of windowing and system events */
    #define NUS_SYSTEM_WINDOW
    
    /* Enables use of vulkan/gpu */
    #define NUS_SYSTEM_GPU
    
    /* Includes relevant files based on above defines */
    #include <NUS_engine.h>
''