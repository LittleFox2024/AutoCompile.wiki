This is a list of some suggested compilation settings

# C++
Compiler: `g++`

Recommended Switches:
* `-o <name>`: Lets you change the output file's name. Otherwise, it will be `a.exe` (Windows) or `a.output` (Linux).

# Python
Compiler: `pyinstaller`

Recommended Switches:
* `--onefile`: Puts the output in one file so that you don't have too much clutter.
* `--uacadmin` (Windows): Set this to require admin approval to run. This is a convenience feature for apps that do administrative tasks, **NOT** a safety feature.
* `-n <name>`: Choose a custom name for the output file. Otherwise, it will be the same as the original .py file, but with a new extension.