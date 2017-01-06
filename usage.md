# Usage
## Compiler
Link libNUS_engine.a in the compiler
---
## Application
To enable specific systems (none enabled by default):

    /* Enables use of [Windowing](windowing) */
    #define NUS_SYSTEM_WINDOW
    
    /* Enables use of [gpu](gpu) */
    #define NUS_SYSTEM_GPU
    
    /* Includes relevant files based on above defines */
    #include <NUS_engine.h>  
