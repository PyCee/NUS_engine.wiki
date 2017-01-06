# Usage
## Compiler  

Link libNUS_engine.a in the compiler  

---
## Application  

Must include engine header  
`#include <NUS_engine.h>`  
  
Defines prior to including will tell specific engine systems to be included  
  
`#define NUS_SYSTEM_WINDOW`  
Enables use of [Windowing](windowing)  
  
`#define NUS_SYSTEM_GPU`  
Enables use of [GPU](gpu)  
  
---  
  
Example  
  
    #define NUS_SYSTEM_WINDOW  
    #define NUS_SYSTEM_GPU  
    #include <NUS_engine.h>  