Example on how to Launch switchres, switch resolution , force resolution and then finally launch a game using bat files in windows.

* Make a simple txt file. Rename the txt file to .bat when done. 

`@echo off`

`REM Change to the directory of the game`

`cd "C:\Program Files (x86)\Steam\steamapps\common\Andro Dunos II"`

`REM Start switchres.exe with the specified arguments`

`switchres.exe 320 240 60 -f 320x240@60 -i C:\ini\switchres.ini -s -l "\"C:\Program Files (x86)\Steam\steamapps\common\Andro Dunos II\andro dunos ii.EXE\"" `