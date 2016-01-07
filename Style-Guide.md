Header Files Required

`pragma once` on all header files

Variable names
* Verbose, **NOT** vn, **USE** varName
* First character should be the type (s for string, i for int, etc)
* Private variables are preceded by underscore then type

Variable name examples
* string sVarName
* private string _sPrivateString

if() { }
class:         ClassName

Example header file (sample.h):
```c
#pragma once
#include <SFML/Graphics.hpp>
//other libraries only included in header file

//declare all functions
int functionName(float fRandomVar);
```
Example file (sample.c)
```c
#include "sample.h"
//only one include

int functionName(float fRandomVar) {
    // 4 space tab indentation
}
```
