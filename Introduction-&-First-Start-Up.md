# Introduction
lightX DevBox is the official development tool of lightX Code, designed to help you with all your lX code. 
lX usage is fairly simple, you can just launch lightX DevBox Terminal and type in your desired commands. 

## First Start-Up 
Launch lX from your Start Menu, and type in `mk program` to make a new code project, and open the IDE. For this example we will use `print('Hello World!')` for our first program, click File at the top and choose Save As... and name it 'HelloWorld', and save it anywhere you like. Notice that lX uses Python, so you can type in python to make your program.

### Run your program
Well Done! You have created your first program, now let's test and run it! Open lightX again, open your program directory in file explorer and tap the text at the top and copy it. In lightX, type `cd` and right click to paste the directory. Press enter and after type `run program` and to run the program type `HelloWorld.lxp`. It should say 'Hello World!'. Congrats! You created your first program, and run it!

### Compile your program
lX can build for Windows, but it is still in BETA, you can build by first opening lightX DB Terminal, then type 'install pkg' then 'compiler' and the wait for it to complete, then 'cd' then 'compiler' after 'run program' and then 'lx requirementsments.txt', this command will download and install all the pip packages you need for the compiler. After, 'run program', and lastly, type 'run.lxp'. This will open our GUI compiler, which you can use to compile .lxp programs.

Well Done! You made your first program and compiled it into a Windows EXE!