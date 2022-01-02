# 08.TestCases : Test cases YAML

Converted several test cases into YAML files.

To do this I used the C++ yaml class on https://github.com/jbeder/yaml-cpp

To include this in Visual Studio I did the following.

* Created a new project by left clicking on Solution "MathLab", Add -> New Project.
* Deleted all the .cpp and .h files added.
* Created a bash shell script to checkout the from the yaml-cpp git repo, called clone_yaml_parser.sh
* Added the C and H files to the yaml project by.
    * Clicking on the "Show all files button" and right clicking and selecting the following directories
        * yaml-cpp/include/yaml-cpp
        * yaml-cpp/src
    * Under project properties for Yaml
        * Added $(SolutionDir)yaml\yaml-cpp\include to C/C++, General, Additional Include Directories
    * Under project properties for MathLab
        * Added $(SolutionDir)yaml\yaml-cpp\include to C/C++, General, Additional Include Directories
        * Added yaml.lib Under Linker, Input, Additional Dependencies.

## clone_yaml_parser.sh

```code
#!/bin/bash
LIBDIR=yaml/yaml-cpp
git clone https://github.com/jbeder/yaml-cpp/ $LIBDIR
cd $LIBDIR
git checkout tags/yaml-cpp-0.7.0 -b v0.7.0
```

