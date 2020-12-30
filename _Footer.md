**HELLO WORLD**

This script prints "Hello World!" to the command line.

What is the Run Box: [Run Box](https://www.computerhope.com/jargon/r/run.html)

What is cmd: [Windows Command Prompt](https://www.lifewire.com/command-prompt-2625840) and [print](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/echo#:~:text=To%20display%20the%20command%20prompt,in%20front%20of%20the%20command.)

```
REM Wait one second so the system can properly attach the device:
DELAY 1000

REM Open the [run box](https://www.computerhope.com/jargon/r/run.htm) with Windows key + r:
GUI r

REM Wait for the Run Box to open:
DELAY 500

REM Tell the run box to open cmd "Hello World!" and then pause so the window does not close:
STRING cmd /c echo Hello World! && pause

REM Push enter to run the command:
ENTER

