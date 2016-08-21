# QtCreator Instructions

* Download the whole QtSDK from https://www.qt.io/download-open-source/ [your distributions QtCreator should be fine too]

## In OSX:
* Install [brew](http://brew.sh) by running: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` 
* In the Terminal install CMake with `brew install cmake`
* In the Terminal run the following commands:

## In Linux
* Ubuntu: in the terminal run: `sudo apt install cmake`
* Fedora: in the terminal run: `sudo dnf install cmake`

In the terminal enter the following commands:

```Bash
mkdir ~/Concordia
cd ~/Concordia
git clone https://github.com/pretyman/comp371-opengl-skeleton
```
* Run QtCreator by either navigating to where you've installed the SDK or your own distributions and follow along:

1. Left click on `File`
2. Left click on `Open File or Project...`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/QtCreator-01-02.jpg) 
3. Navigate to the project source code. If you followed the commands above should be in `$HOME/Concordia/comp371-opengl-skeleton`. Choose the `CMakeLists.txt` file.
4. Left click on `Open`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/QtCreator-03-04.jpg)
5. Select a Desktop kit, the default should work
6. Left click on `Configure Project`. 
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/QtCreator-05-06.jpg)
7. Change the `Working directory` of the program by selecting `Projects`
8. Left click on the `Run` button.
9. Left click `Choose...` next to the working directory
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/QtCreator-07-09.jpg)
10. Navigate to the project source code. 
11. Left click on `Open`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/QtCreator-10-11.jpg)
12. Left click on the debug button to start the program
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/QtCreator-12.jpg) 

