Header Files Required

`pragma once` on all header files

Naming
* Verbose, **NOT** vn, **USE** varName
* First character in variable names should be the type (s for string, i for int, etc)
* Private variables are preceded by underscore then type
* Class names are camel case but start with uppercase (ClassName)

Variable name examples
* string sVarName
* private string _sPrivateString

Spacing syntax
* Space after () and before { }, Example: if() { }
* Paranthesis and opening curl bracket are on same line
* 4 space tabs


Example header file (sample.h):
```cpp
#pragma once
#include <string>
#include <stdio.h>
#include <stdlib.h>
//other libraries only included in header file

//declare the class
class Sample {
    //declare all functions
    private:
        string _sName;
        int _iAge;
    public:
        Sample();
        Sample(string, int);
        void setAge(int);
        string toString();
};
```
Example file (sample.c)
```cpp
#include "sample.h"
//only one include

Sample::Sample() {
    _sName="sample";
    _iAge=0;
}
Sample::Sample(string sNewName, int iNewAge) {
    _sName = sNewName;
    _iAge = iNewAge;
}
void Sample::setAge(int iNewAge) {
    _iAge = iNewAge;
}
string Sample::toString() {
    char cBuffer[21];
    return _sName + " is " + itoa(_iAge,cBuffer,10) + " years old.";
}
```
