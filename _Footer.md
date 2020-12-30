**HELLO WORLD**

This script prints "Hello World!" to the command line.

```
REM Wait one second so the system can properly attach the device:
DELAY 1000

REM Open the [run window](https://www.computerhope.com/jargon/r/run.htm) with Windows key + r:
GUI r

REM Wait for the [run window](https://www.computerhope.com/jargon/r/run.htm) to open:
DELAY 500

REM Tell the [run window](https://www.computerhope.com/jargon/r/run.htm) to open [cmd](https://www.lifewire.com/command-prompt-2625840) and [print](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/echo#:~:text=To%20display%20the%20command%20prompt,in%20front%20of%20the%20command.) "Hello World!" and then pause so the window does not close:
STRING cmd /c echo Hello World! && pause

REM Push enter to run the command:
ENTER

