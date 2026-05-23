@echo off
title [exploring]
color 1C
if "%1" neq "" ( goto %1)
set /p answer=Type the number of your option and press enter : 
if %answer%==1 goto Start_1
if %answer%==2 goto Credits
if %answer%==3 goto Exit
:Exit
cls
echo Thanks for playing!
pause
exit /b
:Credits
cls
echo Credits
echo.
echo Thank you for playing [Title]!
pause
goto Menu
:Start_1
cls
echo You woke up!
echo After a while i thought u would never wake up..
echo you should get going now.. or you will never find your way back home
set /p answer =Will you walk or ask questions?
if %answer%==ask goto Ask_1
if %answer%==walk goto Walk_1
pause
:Ask_1
echo You ask the mysterious figure before you where you are?
pause
goto Walk_1
echo You start walking in a direction unknown and you see a nearby tree
pause
cls
set /p answer=Would you like tto save? [y/n]
if %answer%=='y' goto 'Save'
if %answer%=='no'goto 'Start_2'
:Save
goto Start_2