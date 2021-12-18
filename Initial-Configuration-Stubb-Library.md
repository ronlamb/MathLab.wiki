# Initial Configuration: Create Stubb Library

After creating the project, Visual Studio will create the following header and cpp files.

* framework.h
* pch.h
* MathLib.cpp
* pch.cpp

Visual studio likes to create mixed case files.  However I have had to clean up so many issues over the years caused by two files with the same name, other than their case has caused problems loading the file in windows, that I always name the files in lower case.

So I renamed MathLib.cpp.  You would think this is simple, however just renaming the file in Visual Studio to lower case, doesn't change the name in Windows.  To get around this I had to delete the file and recreate it using the following steps.

Right Click the MathLib.cpp file and choose remove.

Right Click "Source Files", choose Add -> New Item and choose "C++ File (.cpp)" and enter mathlib.cpp in the Name field.

<img src="images/00_Configuration/Add_mathlib.png"></img>

As I place holder I added the following lines.

```c++
#include "pch.h"
#include "framework.h"
#include "basematrix.h"
```