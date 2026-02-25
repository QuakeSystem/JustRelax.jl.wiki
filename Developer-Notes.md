 1.	MATLAB
Add your project to the matlab PATH so VSC can run without changing working directory. Otherwise, it will give you a warning pop-up and ask you to change working directory every time.
•	In a VSC MATLAB terminal, run these three commands
o	rootFolder = /path/to/directory/
o	addpath(genpath(rootFolder))
o	savepath 	(to make it permanent)

2.	(Auto-)formatters
When collaborating on code, it can be convenient to agree and enforce a certain default lay-out of the code. Some examples are the amount of spaces that are used for an indent, whether to write an equation as y=ax+b or y = a * x + b, or whether or not to split long lines of code over multiple lines. Python has a community-agreed standard style called [PEP8](https://peps.python.org/pep-0008/). I’ve had a look and found standards for C, MATLAB and Julia, although I am not certain if these are community wide. The benefit of using a standard is a very readable code. 
Formatters are (custom) extensions of Visual Studio Code that format your code when pressing Option + Shift + F (Mac) or Shift + Alt + F (Windows). I’ve learned to use auto-formatters, which automatically format your code when saving the document. Very convenient!
Below I’ve provided a step-by-step walk-through how to set up an auto-formatter for Julia, C, MATLAB and Python. The Python method is widely used. The other formats are not certain yet if it follows a format. Bert will ask during Hackathon ’25 whether GPU4GEO uses a certain format.
a.	https://github.com/fredrikekre/Runic.jl
b.	JustRelax uses Runic for formatting. Its strict and makes all files the same lay-out to improve workflow in a team.
c.	ChatGPT prompt I used to learn more: ‘ the project i work on, justrelax.jl, mentions it uses code style ' runic.jl'. please elaborate, and can you help with how i use it? Im used to using Black formatter in python and format on save. is this similar and how do i use it’ 
d.	In VSC bash terminal:
i.	Add Runic and creates a new environment for it. This way, we don’t add this clutter to the main project JustRelax.	
1.	julia --project=@runic --startup-file=no -e 'using Pkg; Pkg.add("Runic")'
ii.	Add executables for runic so we can run it from the command line
1.	curl -fsSL -o ~/.local/bin/runic https://raw.githubusercontent.com/fredrikekre/Runic.jl/refs/heads/master/bin/runic
2.	chmod +x ~/.local/bin/runic
3.	curl -fsSL -o ~/.local/bin/git-runic https://raw.githubusercontent.com/fredrikekre/Runic.jl/refs/heads/master/bin/git-runic
4.	chmod +x ~/.local/bin/git-runic
5.	If directory ~/.local/bin not found
a.	mkdir ~/.local/bin
iii.	add Runic to $PATH, so the terminal/shell knows where to find it
1.	For Temporary use, type in terminal: 
a.	export PATH="$HOME/.local/bin:$PATH"
2.	For everytime, add the above line to ~/.bashrc and reload using ‘source ~/.bashrc’ 
3.	Verify installation using ‘ runic –help’ or ‘runic --version’ 
iv.	To format a file or folder by hand, run 
1.	runic --inplace <path/to/file/or/directory>
v.	Setup auto-format upon save (very handy!)
1.	Install the VS Code extension Custom Local Formatters.
2.	Install juliaformatter in the Julia REPL
3.	and go to settings.json and set auto-formatting to on:
"[julia]": {“editor.formatOnSave": true,
 "editor.defaultFormatter": "julialang.language-julia"	
}

3.	Auto formatter for Matlab
There is a convenient formatter for Matlab too.
•	Install Matlab, VSC and the Matlab extension for VSC by MathWorks. 
o	Verify the installation by typing in the vsc terminal ‘where matlab’, by observing ‘MATLAB: Connected’ in the bottom bar, and by running a .m file.
•	Find, in the Extensions pane, ‘matlab-formatter’ by AftenWiesel and install.
•	You can execute this by using Option + Shift + F (Mac) or Shift + Alt + F
•	To auto-format upon saving, add this to settings.json
o	    "[matlab]": {
o	        "editor.defaultFormatter": "MatlabFormatter.matlab-formatter",
o	        "editor.formatOnSave": true}
•	This will make your editor save Matlab files using AftenWiesel-matlab-formatter.

4.	Auto-formatter for C
A quick chatgpt search pointed me to the autoformatter LLVM/Clang-Format. These are part of the same overarching project. I did not ask further questions.
Install LLVM
https://github.com/llvm/llvm-project/releases/tag/llvmorg-18.1.8
find LLVM-18.1.8-win64.exe if youre working on Windows
During installation, make sure to check the flag to add the location of the program to PATH. This is how VSC will find the program.
Add clang-format in Visual Studio Code
Go to the Extensions tab in the left panel (or press Ctrl+Shift+X)
search for Clang-Format, by author Xaver Hellauer
Press the blue ‘install’ button

Set up the formatter
Press Ctrl+Shift+P to show all commands
run ‘Preferences: open User settings (JSON)’
This will open settings.json, where all your user settings are saved.
Add to this file     
"clang-format.executable": "C:\\Program Files\\LLVM\\bin\\clang-format.exe"
or if you did not install it in the default directory, then change it so it points to clang-format.exe.
 
Set up auto-formatting on saving file
Add this to the file
    "[c]": { "editor.defaultFormatter": "xaver.clang-format", editor.formatOnSave": true },
 
This will make your editor save c-language files using clang-format.


 5.	Advanced Visual Code extensions
Install the IDE of your choice. We recommend Visual Studio Code.
List of useful Visual Code extensions Extensions help to make the development progress easier and more consistent. If you discover a fancy new extension, share it with your teammates!
•	autoDocstring - Python Docstring Generator: after starting a docstring (""") press enter to create a dockstring template.
•	Black - Python code formatter: auto formatting python code to follow PEP8 style. Run black cable_tracker/* in terminal for formatting files. Set up auto execution of black after saving a file (see section below).
•	Jupyter: Run jupyter notebooks inside Visual Code.
•	Markdown All in One: Include a Markdown preview reader for rendering markdown files.
•	Pylance: Make the editor understanding Python commands. Really useful in combination with type hinting (see section below)
•	Python: Include additional tools for Python development
•	MATLAB: Run MATLAB scripts in VSC. Make sure MATLAB is linked and connected with “MATLAB.installpath” in settings.json.
•	Rewrap: automatic start a new line when text in docstrings extends end of line
•	Code Spell Checker: mark wrong spelled words with blue lines.

Advanced visual code settings
Visual Code can format your code every time a file is saved using black and isort. This helps to comply with our coding practices. It must be manually set up following the [instructions](https://cereblanco.medium.com/setup-black-and-isort-in-vscode-514804590bf9).
black is a python library which is also part of the requirement.txt file and formats code into [PEP8](https://www.python.org/dev/peps/pep-0008/) standard. PEP8 is the recommended python formatting style, developed by the Python foundation.
Best Coding practices
Best coding practices are rules we agreed on as software developers. We try to follow them in all situations.
Code formatting: [PEP8](https://www.python.org/dev/peps/pep-0008/)
PEP8 is the code formatting style we use. Please follow it at all times. Use the library black at auto-save and you never have to worry again to follow the PEP8 standard.
Docstrings: PEP257
Docstrings are the first lines of classes and functions which describe their purpose. They start with """. Our Docstrings follow the [PEP257](https://www.python.org/dev/peps/pep-0257/) standard by the Python foundation. Please read it and compare it with already existing Docstrings in our code base.
We use the Google Style Python Docstrings following the PEP484 type hinting. See the following example:
def function_with_pep484_type_annotations(param1: int, param2: str) -> bool:
    """Example function with PEP 484 type annotations.

    Args:
        param1: The first parameter.
        param2: The second parameter.

    Returns:
        The return value. True for success, False otherwise.

    """
Type hinting: PEP484
Type hinting is code which describes the type of function input and return variables. It is extra code which is ignored by the Python interpreter since python does [dynamic typing](https://www.futurelearn.com/info/courses/python-in-hpc/0/steps/65121#:~:text=Dynamic%20typing%20means%20that%20the,to%20a%20string%20produces%20error.). Writing typing in function declarations, however, are useful for two reasons. First, a developer directly understands which type variables have. This makes code easier to read. Second, Visual Code (with the Pylance extension) understands these types! This means, it can do auto-complete and spell checks for you: really useful.
Type hinting is describes in [PEP484](https://www.futurelearn.com/info/courses/python-in-hpc/0/steps/65121#:~:text=Dynamic%20typing%20means%20that%20the,to%20a%20string%20produces%20error.).
Boy/Girl-scout rule
The famous software developer Uncle Bob (yes, I'm not kidding) formulated the girl/boy-scout rule: Always leave the code better than you found it. Read [this](https://www.stepsize.com/blog/how-to-be-an-effective-boy-girl-scout-engineer#:~:text=Most%20engineers%20have%20heard%20of,wouldn't%20deteriorate%20so%20relentlessly.) article for more information.
The code-base belongs to the development team. We all own it. Therefore, we are all responsible for its health. When you see something complicated or wrong, make it better. Check in particular dockstrings for spelling, grammatical mistakes and content. Do you understand the function or class by just reading the dockstring? Is the dockstring up-to-date? If not, rewrite the dockstring. The same holds for documentation like this one.
The SOLID principle
Another set of rules by Uncle Bob: the SOLID principle for object-oriented-programming. [Read](https://www.hashbangcode.com/article/solid-principles-python) or [watch](https://www.youtube.com/watch?v=pTB30aXS77U) this nice tutorial for a good overview. 1.	MATLAB
Add your project to the matlab PATH so VSC can run without changing working directory. Otherwise, it will give you a warning pop-up and ask you to change working directory every time.
•	In a VSC MATLAB terminal, run these three commands
o	rootFolder = /path/to/directory/
o	addpath(genpath(rootFolder))
o	savepath 	(to make it permanent)
2.	(Auto-)formatters
When collaborating on code, it can be convenient to agree and enforce a certain default lay-out of the code. Some examples are the amount of spaces that are used for an indent, whether to write an equation as y=ax+b or y = a * x + b, or whether or not to split long lines of code over multiple lines. Python has a community-agreed standard style called [PEP8](https://peps.python.org/pep-0008/). I’ve had a look and found standards for C, MATLAB and Julia, although I am not certain if these are community wide. The benefit of using a standard is a very readable code. 
Formatters are (custom) extensions of Visual Studio Code that format your code when pressing Option + Shift + F (Mac) or Shift + Alt + F (Windows). I’ve learned to use auto-formatters, which automatically format your code when saving the document. Very convenient!
Below I’ve provided a step-by-step walk-through how to set up an auto-formatter for Julia, C, MATLAB and Python. The Python method is widely used. The other formats are not certain yet if it follows a format. Bert will ask during Hackathon ’25 whether GPU4GEO uses a certain format.
a.	https://github.com/fredrikekre/Runic.jl
b.	JustRelax uses Runic for formatting. Its strict and makes all files the same lay-out to improve workflow in a team.
c.	ChatGPT prompt I used to learn more: ‘ the project i work on, justrelax.jl, mentions it uses code style ' runic.jl'. please elaborate, and can you help with how i use it? Im used to using Black formatter in python and format on save. is this similar and how do i use it’ 
d.	In VSC bash terminal:
i.	Add Runic and creates a new environment for it. This way, we don’t add this clutter to the main project JustRelax.	
1.	julia --project=@runic --startup-file=no -e 'using Pkg; Pkg.add("Runic")'
ii.	Add executables for runic so we can run it from the command line
1.	curl -fsSL -o ~/.local/bin/runic https://raw.githubusercontent.com/fredrikekre/Runic.jl/refs/heads/master/bin/runic
2.	chmod +x ~/.local/bin/runic
3.	curl -fsSL -o ~/.local/bin/git-runic https://raw.githubusercontent.com/fredrikekre/Runic.jl/refs/heads/master/bin/git-runic
4.	chmod +x ~/.local/bin/git-runic
5.	If directory ~/.local/bin not found
a.	mkdir ~/.local/bin
iii.	add Runic to $PATH, so the terminal/shell knows where to find it
1.	For Temporary use, type in terminal: 
a.	export PATH="$HOME/.local/bin:$PATH"
2.	For everytime, add the above line to ~/.bashrc and reload using ‘source ~/.bashrc’ 
3.	Verify installation using ‘ runic –help’ or ‘runic --version’ 
iv.	To format a file or folder by hand, run 
1.	runic --inplace <path/to/file/or/directory>
v.	Setup auto-format upon save (very handy!)
1.	Install the VS Code extension Custom Local Formatters.
2.	Install juliaformatter in the Julia REPL
3.	and go to settings.json and set auto-formatting to on:
"[julia]": {“editor.formatOnSave": true,
 "editor.defaultFormatter": "julialang.language-julia"	
}

3.	Auto formatter for Matlab
There is a convenient formatter for Matlab too.
•	Install Matlab, VSC and the Matlab extension for VSC by MathWorks. 
o	Verify the installation by typing in the vsc terminal ‘where matlab’, by observing ‘MATLAB: Connected’ in the bottom bar, and by running a .m file.
•	Find, in the Extensions pane, ‘matlab-formatter’ by AftenWiesel and install.
•	You can execute this by using Option + Shift + F (Mac) or Shift + Alt + F
•	To auto-format upon saving, add this to settings.json
o	    "[matlab]": {
o	        "editor.defaultFormatter": "MatlabFormatter.matlab-formatter",
o	        "editor.formatOnSave": true}
•	This will make your editor save Matlab files using AftenWiesel-matlab-formatter.

4.	Auto-formatter for C
A quick chatgpt search pointed me to the autoformatter LLVM/Clang-Format. These are part of the same overarching project. I did not ask further questions.
Install LLVM
https://github.com/llvm/llvm-project/releases/tag/llvmorg-18.1.8
find LLVM-18.1.8-win64.exe if youre working on Windows
During installation, make sure to check the flag to add the location of the program to PATH. This is how VSC will find the program.
Add clang-format in Visual Studio Code
Go to the Extensions tab in the left panel (or press Ctrl+Shift+X)
search for Clang-Format, by author Xaver Hellauer
Press the blue ‘install’ button

Set up the formatter
Press Ctrl+Shift+P to show all commands
run ‘Preferences: open User settings (JSON)’
This will open settings.json, where all your user settings are saved.
Add to this file     
"clang-format.executable": "C:\\Program Files\\LLVM\\bin\\clang-format.exe"
or if you did not install it in the default directory, then change it so it points to clang-format.exe.
 
Set up auto-formatting on saving file
Add this to the file
    "[c]": { "editor.defaultFormatter": "xaver.clang-format", editor.formatOnSave": true },
 
This will make your editor save c-language files using clang-format.
 5.	Advanced Visual Code extensions
Install the IDE of your choice. We recommend Visual Studio Code.
List of useful Visual Code extensions Extensions help to make the development progress easier and more consistent. If you discover a fancy new extension, share it with your teammates!
•	autoDocstring - Python Docstring Generator: after starting a docstring (""") press enter to create a dockstring template.
•	Black - Python code formatter: auto formatting python code to follow PEP8 style. Run black cable_tracker/* in terminal for formatting files. Set up auto execution of black after saving a file (see section below).
•	Jupyter: Run jupyter notebooks inside Visual Code.
•	Markdown All in One: Include a Markdown preview reader for rendering markdown files.
•	Pylance: Make the editor understanding Python commands. Really useful in combination with type hinting (see section below)
•	Python: Include additional tools for Python development
•	MATLAB: Run MATLAB scripts in VSC. Make sure MATLAB is linked and connected with “MATLAB.installpath” in settings.json.
•	Rewrap: automatic start a new line when text in docstrings extends end of line
•	Code Spell Checker: mark wrong spelled words with blue lines.

Advanced visual code settings
Visual Code can format your code every time a file is saved using black and isort. This helps to comply with our coding practices. It must be manually set up following the [instructions](https://cereblanco.medium.com/setup-black-and-isort-in-vscode-514804590bf9).
black is a python library which is also part of the requirement.txt file and formats code into [PEP8](https://www.python.org/dev/peps/pep-0008/) standard. PEP8 is the recommended python formatting style, developed by the Python foundation.
Best Coding practices
Best coding practices are rules we agreed on as software developers. We try to follow them in all situations.
Code formatting: [PEP8](https://www.python.org/dev/peps/pep-0008/)
PEP8 is the code formatting style we use. Please follow it at all times. Use the library black at auto-save and you never have to worry again to follow the PEP8 standard.
Docstrings: PEP257
Docstrings are the first lines of classes and functions which describe their purpose. They start with """. Our Docstrings follow the [PEP257](https://www.python.org/dev/peps/pep-0257/) standard by the Python foundation. Please read it and compare it with already existing Docstrings in our code base.
We use the Google Style Python Docstrings following the PEP484 type hinting. See the following example:
def function_with_pep484_type_annotations(param1: int, param2: str) -> bool:
    """Example function with PEP 484 type annotations.

    Args:
        param1: The first parameter.
        param2: The second parameter.

    Returns:
        The return value. True for success, False otherwise.

    """
Type hinting: PEP484
Type hinting is code which describes the type of function input and return variables. It is extra code which is ignored by the Python interpreter since python does [dynamic typing](https://www.futurelearn.com/info/courses/python-in-hpc/0/steps/65121#:~:text=Dynamic%20typing%20means%20that%20the,to%20a%20string%20produces%20error.). Writing typing in function declarations, however, are useful for two reasons. First, a developer directly understands which type variables have. This makes code easier to read. Second, Visual Code (with the Pylance extension) understands these types! This means, it can do auto-complete and spell checks for you: really useful.
Type hinting is describes in [PEP484](https://www.futurelearn.com/info/courses/python-in-hpc/0/steps/65121#:~:text=Dynamic%20typing%20means%20that%20the,to%20a%20string%20produces%20error.).
Boy/Girl-scout rule
The famous software developer Uncle Bob (yes, I'm not kidding) formulated the girl/boy-scout rule: Always leave the code better than you found it. Read [this](https://www.stepsize.com/blog/how-to-be-an-effective-boy-girl-scout-engineer#:~:text=Most%20engineers%20have%20heard%20of,wouldn't%20deteriorate%20so%20relentlessly.) article for more information.
The code-base belongs to the development team. We all own it. Therefore, we are all responsible for its health. When you see something complicated or wrong, make it better. Check in particular dockstrings for spelling, grammatical mistakes and content. Do you understand the function or class by just reading the dockstring? Is the dockstring up-to-date? If not, rewrite the dockstring. The same holds for documentation like this one.
The SOLID principle
Another set of rules by Uncle Bob: the SOLID principle for object-oriented-programming. [Read](https://www.hashbangcode.com/article/solid-principles-python) or [watch](https://www.youtube.com/watch?v=pTB30aXS77U) this nice tutorial for a good overview.