Welcome to the PyomoTutorial wiki!

# 1. Install Anaconda:
Download the installer from:
https://www.anaconda.com/download

Follow the installation instructions for your OS:
https://docs.anaconda.com/anaconda/install/

# 2. Create a Python virtual environment
https://docs.anaconda.com/navigator/getting-started/#managing-environments

**Make sure the environment you just created is active from now on**

# 3. Test the Python installation:
On Windows, you will access Anaconda’s Python from the “Anaconda Prompt” application. On
the mac, you will use the terminal application. Both of these are command line interfaces that
allow you to run Python code. Open “Anaconda Prompt” or a terminal app.

Type `python --version`, and you should see something similar to:
Python 3.11.5

Type `python`. You should see something similar to:
Python 3.11.5 | packaged by Anaconda, Inc. | (main, Sep 11 2023, 13:26:23) [MSC v.1916 64 bit
(AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.

Try writing some Python code to test, e.g.,
`>>>print(‘Hello world!')`

Type `exit()` if everything is working correctly.

# 4. Install Pyomo:
From the prompt (terminal application on Mac or Anaconda Prompt on
Windows) type: `conda install c conda forge pyomo` 
If it's not working, try `pip install pyomo`

Test your pyomo installation with `pyomo --version`. You should see something
similar to the following:

Pyomo 6.6.2 ( CPython 3.11.5 on Windows 10)

# 5. Install glpk

From the prompt, type: 
`conda install c conda forge glpk`
If it's not working on Mac, try `brew install pyomo`

Test the glpk solver. 
Type `glpsol --version`. You should see something like:
GLPSOL GLPK LP/MIP Solver 5.0
Copyright (C) 2000 2020 Free Software Foundation, Inc.
# 5. Install Ipopt
From the prompt type: `conda install c conda forge ipopt`
Test the Ipopt solver. Type `ipopt --version`. You should see something like:
Ipopt 3.13.2 (x86_64 w64 mingw32), ASL(20190605)

# 6. (Optional)
[Setup conda python environment in VS code](https://docs.anaconda.com/working-with-conda/ide-tutorials/vscode/)

[Apply copilot student membership](https://docs.github.com/en/copilot/managing-copilot/managing-copilot-as-an-individual-subscriber/managing-your-copilot-subscription/getting-free-access-to-copilot-as-a-student-teacher-or-maintainer)

[Setup copilot in VS code](https://code.visualstudio.com/docs/copilot/setup)
