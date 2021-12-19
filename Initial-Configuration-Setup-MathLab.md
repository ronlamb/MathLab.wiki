# Initial Configuration: Setup MathLab project

Now that the project is setup we have to do a few things.  First off the version defaults to C++14.  However this project is in the new C++20 standard so we need to update to the new standared.

## Update to C++20 standard.

In Solution Explorer right click on the MathLab Project

<table>
<tr><th>Right click on MathLab Project</th>
<th>Select Properties</th>
</tr>
<tr>
<td><img src="images/00_Configuration/Configuration_MathLab_Project.png"></img></td>
<td><img src="images/00_Configuration/Configuration_Properties.png"></img></td>
</tr>
</table>

Which brings up the Configuration window.  The next section describes the settings to select on each screen.

### Configuration Properties->General tab

Set the C++ Language Standard to ISO C++20 Standard

<img src="images/00_Configuration/Configuration_General.png"></img>

## MathLib library.

Most of the time when I attempt to exercise a new standard, I try to get as close as possible to an actual project I would work on in my career.  So I typically build it as a library.

So the next step is to point MathLab to the MathLib library.

### Configuration Properties -> C/C++

This project will eventually have a static linked library called MathLib, and eventually unit tests.  For the initial setup, only a stub static library will be created, basically to test the functionality.

So the project will need to setup some include directories. So select the C/C++ General panel.

<img src="images/00_Configuration/Config_Cpp_General.png"></img>

### Additional Include Directories
So on this screen under "General" enter following value into **Additional Include Directories**

<table>
<tr><th>Select "Additional Include Directories" Click the arrow at the right of the field and choose <Edit..></th>
<th>On the Additional Include Directories Dialog click into the edit box and enter<br>
$(SolutionDir)MathLib</th>
</tr>
<tr>
<td><img src="images/00_Configuration/Config_Cpp_General_Additional_Include.png"></img></td>
<td><img src="images/00_Configuration/AdditionalIncludeDirectoriesScreen.png"></img></td>
</tr>
</table>

Click OK and the Additional Include Directories sections should show the following:

**$(SolutionDir)MathLib;%(AdditionalIncludeDirectories)**

### Additional Library Directories

The next step is to point the linker to the compiled library.  Under **Linker -> General** enter $(OutDir) into the AdditionalLibraryDirectories, using the same steps as shown in Additional Include Directories above.

When complete the Screen should look similar to the following.

<img src="images/00_Configuration/AdditionalLibraryDirectories.png"></img>

Then add the library MathLib.lib to the Additional Dependencies field on the Input panel.  When done it should look like the following.

<img src="images/00_Configuration/Library_Input_Dependencies.png"></img>

Now you need to create create MathLib project so click on [Create MathLib project](Initial-Configuration-Create-MathLib).