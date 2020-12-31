**HELLO WORLD**

This script prints "Hello World!" to the command line.

What is the Run Box: [Run Box](https://www.computerhope.com/jargon/r/run.htm)

What is cmd: [Windows Command Prompt](https://www.lifewire.com/command-prompt-2625840)

```
REM Wait one second so the system can properly attach the device:
DELAY 1000

REM Open the [run box](https://www.computerhope.com/jargon/r/run.htm) with Windows key + r:
GUI r

REM Wait for the Run Box to open:
DELAY 500

REM Tell the run box to open cmd and print "Hello World!" and then pause so the window does not close:
STRING cmd /c echo Hello World! && pause

REM Push enter to run the command:
ENTER
```