# Initial Configuration

## Set Configuration Properties

The first step is to setup the Configuration Properties for the project.

## Detailed Instructions

I hadn't used Visual Studio for a while when I started this project, having coded mostly in Linux the last fifteen years, so I had a bit of a stumbling block. In order to not have to  stumble around as much the next time, I am a being a lot more detailed in this section than I will in later sections of the Wiki.

If you are pretty knowledgable on Visual Studio you can switch to the next section.

* [Create MathLab project](Create-MathLab-Project)
* [Setup MathLab project](Initial-Configuration-Setup-MathLab)
* [Create MathLib project](Initial-Configuration-Create-MathLib)
* [Create Stubb Library](Initial-Configuration-Stubb-Library)

## Summary 

In summarization the steps are:
* Create a new Console Application called MathLab
* In the newly created project create a new Static Library called MathLib
* In the MathLab project
    * rename MathLab.cpp to mathlab.cpp
    * Under General 
        * Set C++ Language Standard to: ISO C++20 Standard
    * Under C/C++
        * Add "$(SolutionDir)MathLab" to Additional Include Directories
    * Under Linker
        * Under General add "$(OutDir)" to Additional Library Directories
        * Under Input add MathLib.lib to Additional Dependencies
* Create a simple class under MathLib.
    * Make sure the class has a .cpp file that can be linked.
* Update mathlib.cpp to call the simple class.