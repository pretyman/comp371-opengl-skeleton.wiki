# Visual Sutdio Instructions

* [Download the repository](https://github.com/pretyman/comp371-opengl-skeleton/archive/master.zip) or `git clone https://github.com/pretyman/comp371-opengl-skeleton`
* [Download CMake](https://cmake.org/download/)
* Run it and follow along:

1. Click on `Browse Source`
2. Navigate to the where the repository was uncompressed/cloned and click on `Select Folder`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-01-02.jpg) 
3. It becomes cleaner to submit if you choose a different folder for the build folder. You can select all the text for the source folder by double clicking it in the text box, copying with `Control + C`
4. Paste with `Control + V` the text in the build folder text box and type `-build` to add it at the end.
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-03-04.jpg)
5. Click `Configure` button and choose the type of compiler. 
6. The `Use default native compilers` works for Visual Studio 2015
7. Click `Finish`, and it should start the configuring stage of CMake, this can take a while, be patient.
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-05-07.jpg)
8. Click `Generate` to generate the Visual Studio solution file.
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-08.jpg)
9. Go to the folder chosen as the build folder
10. Double click  the **solution file** (pay attention at the icon or if your view options shows extensions, the file has `.sln` extension`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-09-10.jpg)
11. With visual studio open, in the Solution Explorer, left click on the project `comp371-opengl-skeleton`
12. Right click on `Set as StartUp Project`, to make it the project to run when you start debugging.
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-11-12.jpg) 
13. In the Solution Explorer, left click on the project `comp371-opengl-skeleton`
14. Left click on `Properties`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-13-14.jpg) 
15. Left click on `Debugging`
16. We are going to change the `Working Directory` to point to where the source code is, so it finds the shaders. So left click on it.
17. The down arrow should appear. Left click it.
18. Choose `Browse` and navigate to the directory where you put the source.
19. Left click `OK`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-15-19.jpg) 
20. Debug the project by starting debug with `Control + F5`. Holding `Control` keeps the console window open when the application exits, which can be very useful to read the messages written.
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Visual-Studio-20.jpg) 
