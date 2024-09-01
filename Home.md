Welcome to the PyomoTutorial wiki!

# 1. Install Anaconda:
Download the installer from:
https://www.anaconda.com/download

Follow the installation instructions for your OS:
https://docs.anaconda.com/anaconda/install/

# 2. Test the Python installation:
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

# 3. Install Pyomo:
From the prompt (terminal application on Mac or Anaconda Prompt on
Windows) type: `conda install c conda forge pyomo`
Test your pyomo installation with `pyomo --version`. You should see something
similar to the following:
Pyomo 6.6.2 ( CPython 3.11.5 on Windows 10)
