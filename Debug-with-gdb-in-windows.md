
Steps to Set PDB and Source Code in Visual Studio:
1.	Open the Executable for Debugging:
* 	Open Visual Studio.
* 	Go to File > Open > Project/Solution.
* 	In the file dialog, change the file type to Executable Files (.exe) and select your .exe file.
2.	Configure the Debugging Options for the Executable:
* 	After opening the executable, Visual Studio will treat it as a debugging target.
* 	Go to Project > Properties (or right-click on the executable in the Solution Explorer and select Properties).
* 	Under Configuration Properties, go to Debugging.
	Command: The path to the .exe file should already be set here.
	Command Arguments: If your executable needs any command-line arguments, enter them here.
	Working Directory: Set the working directory if your executable relies on specific files or configuration files located in a particular directory.
3.	Set PDB File Location:
o	Go to Tools > Options.
o	In the Options dialog, navigate to Debugging > Symbols.
o	Under Symbol file (.pdb) locations, click the folder icon and add the directory path where your PDB file is located.
o	Visual Studio will load the symbols from the specified directory when you start debugging.
o	Make sure the Load all modules, unless excluded option is selected under Debugging > Symbols, so that Visual Studio automatically tries to load the symbols for your .exe.
4.	Set Source Code Location:
o	In the Options dialog, go to Debugging > General.
o	Ensure that the option Enable Just My Code is unchecked. This allows you to debug external code, even without a full Visual Studio solution.
o	In the Debugging > Symbols window, scroll down to Cache symbols in this directory and set a directory to cache symbol files if needed.
5.	Provide Source Code Path Manually (When Debugging):
o	Once you start debugging, Visual Studio may prompt you to find the source files if they are not in the original location (as defined in the PDB file).
o	Open the source code files manually by going to File > Open > File in Visual Studio, then browse to the source file(s) on your local machine.
o	If Visual Studio cannot locate the source file automatically, it will display a dialog asking you to browse to the correct file location. You can manually specify the path to the source code at this point.
6.	Set Breakpoints:
o	Once the symbols are loaded, open your source code in Visual Studio, either from the manually opened files or when prompted, and set breakpoints.
o	If the PDB file matches the .exe, your breakpoints should become active, and you will be able to debug as usual.
7.	Start Debugging:
o	After setting everything up, press F5 to start debugging.
o	Visual Studio will launch the .exe and load the PDB symbols, associating them with the source code files you provided.
o	If everything is correctly configured, the breakpoints will be hit when the relevant code is executed.
Summary:
•	PDB File Location: Configure the location of the PDB file in Tools > Options > Debugging > Symbols.
•	Source Code Location: Open the source code manually in Visual Studio and, if prompted, provide the location of the source files to match the PDB paths.
•	Start Debugging: After configuring the paths, start debugging, and Visual Studio will attach the PDB symbols to the source files, enabling you to step through the code.
