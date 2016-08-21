# Xcode Instructions

* Make sure you have Xcode installed and command line tools
* Install [brew](http://brew.sh) by running in the Terminal: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` 
* In the Terminal install CMake with `brew install cmake`
* In the Terminal run the following commands:

```Bash
mkdir ~/Concordia
cd ~/Concordia
git clone https://github.com/pretyman/comp371-opengl-skeleton
cmake -Hcomp371-opengl-skeleton -Bcomp371-opengl-skeleton-xcode -G"Xcode"
open comp371-opengl-skeleton-xcode/comp371-opengl-skeleton.xcodeproj/
```
* Xcode will open and you can follow along:

1. Left click on the `ALL BUILD` target
2. Left click on the `comp371-opengl-skeleton` target to select it
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Xcode-01-02.jpg) 
3. Left click on `Product`
4. Choose `Scheme`
5. Left click `Edit Scheme...`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Xcode-03-05.jpg)
6. Left click on `Run`
7. Left click on `Options`
8. Check the `Use custom working directory:` checkbox
9. Left click on the folder icon
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Xcode-06-09.jpg)
10. Navigate to where the source is (if you followed this tutorial should be in your `$HOME/Concordia`)
11. Left click on `Choose`
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Xcode-10-11.jpg)
12. Left click the `Play` button to run the program
![](https://github.com/pretyman/comp371-opengl-skeleton/wiki/images/Xcode-12.jpg) 

