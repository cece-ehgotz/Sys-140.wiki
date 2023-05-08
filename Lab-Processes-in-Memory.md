Cece Ehgotz
9/22/22
Lab Processes in Memory

Take a screenshot that shows the Firefox process in the list. Highlight or mark this screenshot to indicate the Firefox process’s memory address:


How many Handles are open for Firefox? 
189

What is the Process ID for Firefox? 
3276

Take a screenshot of the full path to the Firefox program, and annotate it to highlight this path.


Take a screenshot of the hashes, and annotate it to highlight the hash for the user Sarah:


Take a screenshot of the directory contents, and annotate it to highlight the file that was extracted.  It should be the same size as the file in the above screenshot that starts with executable.XXXX.exe.  The XXXX will be the process ID:


Volatility challenge:

Successfully run any other command in Volatility:

Run the help command shown below. Pick a command other than procdump and attempt to make it run. Try to explain the output. If you can not get it to run, thoroughly explain what happened, including screen snips of the error, if any.

vol.exe -h

Run a command and attempt to explain the output. Include a screenshot of that output:
I couldn’t get my input to work when typed in vol.exe vboxinfor -f firefox it would say “permission denied” I may have been typing the command wrong as I wasn’t sure what the file name would be called.

