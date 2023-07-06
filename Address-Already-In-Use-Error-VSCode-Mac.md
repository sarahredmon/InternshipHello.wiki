# How to fix "System.IO.IOException: Failed to bind to address <address>: Address already in use" in Visual Studio Code for MacOS
## Description of the issue
Sometimes when running .NET Core applications from Visual Studio Code, the port that is used to run the application can not be cleared out correction, causing an error when you try to run the application again.  The steps below will allow you to resolve this using Terminal.
## Find "Process ID" of the port
> NOTE: in all steps below, replace $PORT with the number listed after the colon in the address listed in the error.  (For example 5062)
- In terminal, type `sudo lsof -i -P | grep LISTEN | grep :$PORT`
- Enter your mac password to run this command. It may take a few moments for this to finish.
- The second value in the list (a number) will be the process id
## Kill the Process that is holding the port
> NOTE: make sure you are sure you have the correct process ID for this step, you don't want to accidently "kill" a process that should be running.  This value will be represented by $PID in the example below, but it will be something more like 13666
- in terminal, type `sudo kill -9 $PID`
- this will kill (i.e., end) the process running in your port.  Verify this by running the lsof command from the step above.  if everything went correctly, there will be no results found after the process has been killed.