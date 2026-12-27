A Text File Preview tool. Copy any files you wish to preview in "data/..." and simply run "textpreview" in cmd.

COMPILE WITH "gcc main.c -o textpreview"


FLAGS (remove quotation marks)
"-file filename.txt": Prints the contents of ONLY the specified file
"-index N": Prints the contents of ONLY the file recorded at the Nth row in "index.ini"
"-path FP": Takes the full path of a file and prints that file's contents. Where 'FP' is the absolute path.
"--pathend": If your full path has whitespaces, pass this after the file's path.
"-meta": Prints basic metadata of files being displayed in terminal. Works in combination with '-file', '-index', and '-path' commands.
"-copy": If you are accessing a file by its path, pass this command to copy it to 'text-preview/data/...' which will add it to the 'index.ini' for quick access later.
"-clearcache": Deletes all files in 'text-preview/data/...' after a confirmation prompt.
"-help": Prints a summary of the available commands.