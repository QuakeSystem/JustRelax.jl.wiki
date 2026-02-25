# Onboarding to JustRelax

**V1:** 5 Nov 2025 — Bert van Amerongen  
**V2:** 25 Feb 2026 — Bert van Amerongen  

Hi there! This document is a guide to help you install and get started with JustRelax. You will install Visual Studio Code, clone the JustRelax codebase, and run your first mini-application.

If you have any questions or feedback, feel free to contact me at:  
a.j.vanamerongen@uu.nl

---

## 1. First things first

1. Install Microsoft Teams on your device to communicate with the team.  
   We can support you at any step.

2. Obtain a laptop from Utrecht University.
   - This is done via the Secretariaat and GEO-ICT.
   - There is a form to order one; ask someone in the group.

3. First start-up:
   - Log into the Utrecht University Wi-Fi.
   - Accept all software installations from the UU IT department.
   - This is handled through the **“UU apps & services”** app.

4. Install Visual Studio Code.
   - If you plan to work extensively in Python, see **Chapter 5: Advanced Visual Studio Code Extensions**.

---

## 2. Getting started with Julia

1. Install Julia:  
   https://julialang.org/install/

2. Open Visual Studio Code.

3. Go to **Extensions** (icon in the left sidebar).

4. Search for the **Julia** extension by *julialang* and install it.

5. Get comfortable with Julia in a terminal.
   1. Open a terminal (standalone or embedded in VSC).
      - Shortcut in VSC: `Ctrl + \`` or `Cmd + \``
   2. Start Julia by typing:
      ```bash
      julia
      ```
      - Or in VSC: open the Command Palette (`Cmd + Shift + P`) and select  
        **Julia: Start REPL**
   3. The Julia REPL is interactive. Try:
      ```julia
      1 + 1
      ```
   4. Follow this introduction for basic operations:  
      https://unimainzgeo.github.io/JuliaIntro/Basic_Operations/
   5. Enter different REPL modes:
      - `;` → shell mode (use `pwd`, `cd`, `ls`)
      - `]` → package manager
      - `?` → help mode
   6. Press **Backspace** to return to normal Julia mode.

---

## 3. Download the JustRelax.jl repository

1. Go to the JustRelax fork within QuakeSystem:  
   https://github.com/QuakeSystem/JustRelax.jl

2. Click the green **Code** button.

3. Under **Local → HTTPS**, copy the repository URL.

4. Open a terminal and navigate to the directory where you want to place JustRelax.

5. Clone the repository:
    1.	In a terminal, navigate to the folder where you want JustRelax.
    2. Run:  
   ```bash
   git clone https://github.com/QuakeSystem/JustRelax.jl  

1. Open the folder JustRelax.jl in visual studio code.
    * File > Open Folder > select your JustRelax folder.

1. Get familiar with JustRelax.jl.  
    <img width="467" height="585" alt="image" src="https://github.com/user-attachments/assets/4bffadbd-495b-4d06-92fe-9670bd47a2b0" />
    1.	Quick overview:
        * Src/: The source code (all the bits and pieces that make up the JustRelax package).
        * Miniapps/: Working demonstrations of the code.
        * Docs/: all documentation, see below.
        * Test/: tests that JustRelax developers run to check if updates are safe to add.
        * [Project.toml:](https://pkgdocs.julialang.org/v1/toml-files/#Project.toml) A list with all package dependencies that need to be added to the environment to run this project. We’ll address this below.
        * README.md: can be read toward the bottom of the original JustRelax [github](https://ptsolvers.github.io/JustRelax.jl/dev/).
        * AUTHORS.md, CITATION.md, CODE_OF_CONDUCT.md, LICENSE.md, SECURITY.md: Important documents on the ownership and responsibilities of working with JustRelax.
    1.	Read the documentation here: 
        * https://ptsolvers.github.io/JustRelax.jl/dev/man/installation and all other pages you can navigate to in the left navigation bar.
        This site combines all the README.md files found in the codebase. You can find these also in JustRelax.jl/docs/src/man. (Short for ‘manual’. It is quite hidden..)
1. Activate JustRelax  
Activating JustRelax means that we activate the [environment](https://pkgdocs.julialang.org/v1/environments/) of JustRelax. This means that that we load all the necessary dependencies to run JustRelax. The dependencies that make up the environment are listed in [Project.toml](https://pkgdocs.julialang.org/v1/toml-files/#Project.toml).
    1. Open a Julia (REPL) terminal (see above).
    1. Activate the package
    1. Run in the Julia REPL terminal these commands: 
        * using Pkg
        * Pkg.instantiate()
        * Pkg.activate(“.”)
    1. Alternatively: run in the Julia REPL these commands:
        * ] 		(this switches you to the package manager)
        * activate .	(The dot is part of the command.)
        * This makes Julia look, in the current directory (.), for a Project.toml file with a list of the necessary dependencies, installs them and activates the environment.
1. Run the Subduction2D.jl miniapp  
The Subduction2D.jl miniapp is a simple 2D subduction model. It has a main script, and two input files (setup and rheology). This folder also contains MPI versions and others.  
    1.	In VSC: Open the file miniapps\subduction\2D\Subduction2D.jl. 
        1.	Documentation is found here: https://ptsolvers.github.io/JustRelax.jl/dev/man/subduction2D/setup.  
https://ptsolvers.github.io/JustRelax.jl/dev/man/subduction2D/rheology.  
https://ptsolvers.github.io/JustRelax.jl/dev/man/subduction2D/subduction2D    
    1.	Run the script by clicking the Run triangle in the top right.   
11. Find the resulting figures every 10 timestamps under (root/)Subduction2D_APT.   


## Visual Studio Code Shortcuts
Open terminal: Ctrl+` / Cmd + `
Open explorer: Ctrl+E / Cmd + E
Toggle left window: Ctrl+b / Cmd + b
Open Command Palette: Ctrl+Shift+P / Cmd + Shift + P
