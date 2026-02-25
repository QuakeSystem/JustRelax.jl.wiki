# Onboarding to JustRelax

V1: 5nov2025 Bert van Amerongen  
V2: 25feb2026 Bert van Amerongen

Hi there! This document is a quick onboarding guide that is expanding in the coming months. Currently it provides a useful guide to install VSC, JustRelax.jl and run a mini-application to test if your installation went alright.

For the rest, this document has Developer Notes. These notes are on how to install and run MATLAB within VSC, and how to set up auto-formatters within VSC. You’re free to ignore these, these I have written as I installed the software myself, and I will refine these as we need them as a team. Finally, I’ve saved the old developers notes from my previous company at the bottom. It has some useful resources and extension for Python development using VSC. I’ll keep them there for people who are curious, and will refine them later once the project aims are more refined.

## First things first
0.	Install Microsoft Teams on your current device to communicate with the team. We can support you at any step.
1.	Obtain a laptop from Utrecht University
a.	Is done via the Secretariat and GEO-ICT. There s a form how to order, just ask someone in the group.
2.	First start-up: log into Utrecht University wi-fi and accept all softwares that will be installed by the UU IT department. This is done through the app ‘UU apps & services’.
3.	Install Visual Studio Code
a.	If you’re aiming to develop also a lot in Python, check out the recommended extensions in chapter 5: Advanced Visual Code Extensions

## Getting started with Julia
1.	Install Julia https://julialang.org/install/
2.	Open Visual Studio Code.
3.	Go to Extensions (shortcut is in the left bar).
4.	Search for the ‘Julia’ extension by julialang and press install.
5.	Get comfortable with Julia in a terminal
a.	Open a terminal (the application, or the one embedded in VSC. Both are fine.)
i.	The shortcut to the terminal in VSC is Ctrl+` or Cmd + `
b.	Run the command ‘julia’ to open the Julia [REPL](https://docs.julialang.org/en/v1/stdlib/REPL/).
i.	Or, in VSC: Open the Command Palette (Cmd+Shift+P) in Visual Studio Code and select ‘Julia: Start REPL’. 
c.	REPLs are interactive terminals. You can type ‘1+1’ and it returns ‘2’. Follow this guide to run basic commands and get a general feeling for the language: https://unimainzgeo.github.io/JuliaIntro/Basic_Operations/
d.	Type ; (a semicolon) to open [shell mode](https://docs.julialang.org/en/v1/stdlib/REPL/#man-shell-mode).
i.	With this you can use familiar terminal commands like pwd, cd, ls
e.	Type ] (closing square bracket) to open the [package manager.](https://docs.julialang.org/en/v1/stdlib/REPL/#Pkg-mode) 
f.	Type ? (question mark) to open the [help](https://docs.julialang.org/en/v1/stdlib/REPL/#Help-mode) mode
g.	Backspace brings you out of any of these mode back to the default julia mode.
6.	Download our JustRelax.jl repository fork
a.	Go to our JustRelax fork within QuakeSystem https://github.com/QuakeSystem/JustRelax.jl
b.	Click the green button ‘Code’
c.	Under the ‘local’ tab, under ‘HTTPS’, copy the web URL.
d.	In a terminal, navigate to the folder where you want JustRelax.
e.	Run ‘git clone https://github.com/QuakeSystem/JustRelax.jl’
f.	The directory should now be cloned to your device.
7.	Open the folder JustRelax.jl in visual studio code.
a.	File > Open Folder > select your JustRelax folder.
8.	Get familiar with JustRelax.jl
a.	Quick overview:
i.	Src/: The source code (all the bits and pieces that make up the JustRelax package).
ii.	Miniapps/: Working demonstrations of the code.
iii.	Docs/: all documentation, see below.
iv.	Test/: tests that JustRelax developers run to check if updates are safe to add.
v.	[Project.toml:](https://pkgdocs.julialang.org/v1/toml-files/#Project.toml) A list with all package dependencies that need to be added to the environment to run this project. We’ll address this below.
vi.	README.md: can be read toward the bottom of the original JustRelax [github](https://ptsolvers.github.io/JustRelax.jl/dev/).
vii.	AUTHORS.md, CITATION.md, CODE_OF_CONDUCT.md, LICENSE.md, SECURITY.md: Important documents on the ownership and responsibilities of working with JustRelax.
b.	Read the documentation here: 
i.	https://ptsolvers.github.io/JustRelax.jl/dev/man/installation and all other pages you can navigate to in the left navigation bar.
This site combines all the README.md files found in the codebase. You can find these also in JustRelax.jl/docs/src/man. (Short for ‘manual’. It is quite hidden..)
9.	Activate JustRelax
Activating JustRelax means that we activate the [environment](https://pkgdocs.julialang.org/v1/environments/) of JustRelax. This means that that we load all the necessary dependencies to run JustRelax. The dependencies that make up the environment are listed in [Project.toml](https://pkgdocs.julialang.org/v1/toml-files/#Project.toml).
a.	Open a Julia (REPL) terminal (see above).
b.	Activate the package
i.	Run in the Julia REPL terminal these commands: 
1.	using Pkg
2.	Pkg.instantiate()
3.	Pkg.activate(“.”)
ii.	Alternatively: run in the Julia REPL these commands:
1.	] 		(this switches you to the package manager)
2.	activate .	(The dot is part of the command.)
iii.	This makes Julia look, in the current directory (.), for a Project.toml file with a list of the necessary dependencies, installs them and activates the environment.
10.	Run the Subduction2D.jl miniapp
The Subduction2D.jl miniapp is a simple 2D subduction model. It has a main script, and two input files (setup and rheology). This folder also contains MPI versions and others.
a.	In VSC: Open the file miniapps\subduction\2D\Subduction2D.jl
i.	Documentation is found here: https://ptsolvers.github.io/JustRelax.jl/dev/man/subduction2D/setup
https://ptsolvers.github.io/JustRelax.jl/dev/man/subduction2D/rheology
https://ptsolvers.github.io/JustRelax.jl/dev/man/subduction2D/subduction2D 
b.	Run the script by clicking the Run triangle in the top right.
11.	Find the resulting figures every 10 timestamps under (root\)Subduction2D_APT
Visual Studio Code Shortcuts
Open terminal: Ctrl+` / Cmd + `
Open explorer: Ctrl+E / Cmd + E
Toggle left window: Ctrl+b / Cmd + b
Open Command Palette: Ctrl+Shift+P / Cmd + Shift + P
