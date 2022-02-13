# Packages and modules in LightX
Packages are very easy to install and use in lightX DB, they are installed if you want to use a additional feature of lightX DB, such as compiling a lxp program.

To install a package, use 'install pkg' to choose a package and use it, for our example, we are going to install a module called 'example', you can download it using the 'install pkg' command and then 'example' to download it, then use cd to mount the 'example' dir, and then use 'run program' and then 'example.lxp'. Well done, you have installed a external module & run it!

You can download more lightX DB packages by looking and searching for what package you need. Look in the 'packages' branch or look below for a list and what you can download, for upcoming packages, look below for our 'Next & Upcoming Packages' section.

## Next & Upcoming Packages

Our next upcoming packages are going to be:
* **Lightfinder** <br>
    A external package of the official Lightfinder (Legacy) in lightX DB
* **NASM** <br>
A package to help you make your own NASM apps, develop for the LightX OS System or make your own OS. Currently in BETA.

## lightX DevBox Packages

* **lightX Program Compiler** <br>
Pkg name: `compiler` <br>
Usage: Run 'run.lxp' to compile your lxp programs. <br>
* **Example Program** <br>
Pkg name: `example`<br>
Usage: Run 'run.lxp' to see a example text. <br>

## Make your own external package
To get started, think about what features you want your GLIP Pkg to have, or what other program you want to embed into lightX. When you are done, use Python, LXP or .exe compiled apps to make your program, you can also modify the main lightX to make your own command (risky) (only in v2.0 BETA). Code your external package on what it has to do, then use the 'lx package' command to turn it into a lxpkg. 
### Publish Your Package
Make a fork of the 'packages' branch and upload your lxpkg to it, we will examine it, and then publish it to the real lightX DB.  