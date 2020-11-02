# Create Executable File in Python
Many of my students ask, how to create executable file in python. I will show you here step by step process to create executable file in python.
You need third party library to create executable in python, these are:
* Pyinstaller
* Py2exe
* cx_Freeze

Pyinstaller and Py2exe may not work with python 3.5 and 3.6. I recommend you to learn cx_Freeze.

## Let us start installing cx_Freeze first:
open command prompt in windows and use following command to installe cx-Freeze 

`c> pip install cx_Freeze` 

Create a setup.py file in the same folder in which you have your targeted python file ( the file which you want to convert into executable file)

save the following code in setup.py file --- I am using HelloWorld.py

`from cx_Freeze import setup, Executable`

`setup(name = "HelloWorld",version="0.1", description = "This is a test file", executables = [Executable(r"HelloWorld.py")])`

Now Open command prompt and go to the folder where you have both files saved for example my files are saved in c:/Test> and write following command
`c:/Test> python setup.py build`

If everything is good, it will take time to build your executable. 
Now you will see that new folder with name build has been created for you, open build folder you will have another folder exe.win32-3.8, open it you will see your HelloWorld.exe file with some other files. copy your executable file and double click it to run your executable. 

### Congratulations you have successfully created executable file. 



