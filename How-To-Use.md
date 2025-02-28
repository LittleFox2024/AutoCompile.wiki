# Inputs

1. **Compiler**: This is where you type the name of the compiler. You could type just the name if it is in the PATH variable. Otherwise, type the full path to it.
2. **File to Compile**: This is where you type the name of the file you want to compile. It is recommended to type just the name, and leave the path for the working directory.
3. **Working Directory**: This is the folder where it starts. If you give just a filename to compile, it will look for the file from this directory. If left blank, it will use the directory in which AutoCompile is stored.
4. **Switches**: This is where you can type additional switches. You can look on the `Switches and Compilers` page for some common ones to use.

# Buttons

1. **Compile**: This starts the actual compilation
2. **Test Compiler**: This simply checks whether the given compiler exists. It **does not** check whether it actually is a valid compiler. Technically, any file that exists will pass this check, even non-executables like .txt and .pdf files.
3. **Force Error**: This is there for testing purposes only. No real reason to use it.