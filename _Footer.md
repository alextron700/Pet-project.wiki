

THE OLD WAY. NOW PRESERVED, DO NOT TRY IT!
1) click Build -> Build 
2) go to C:\Users\[Your username]\source\repos\The Pet project\x64\Debug and verify there is a .exe file there. 
3) open up powershell and type cd "C:\Users\________\source\repos\The Pet project\x64\Debug" (fill the blank with your username)
4) type dir /X, you'll get something like THEPET~1.EXE nest to The Pet project.exe
5) Take that, and the filepath you want to end up with is something like:
"C:\Users\[Your username]\source\repos\THEPET~1\x64\Debug\THEPET~1.EXE" but replace "THEPET~1" with what you got from step 4. MAKE SURE IT POINTS TO THE EXECUTABLE!
6) Go into powershell and go into Settings ( ctrl + , ) ->Startup->launch size and set it to 256 x 224. You'll need to relaunch powershell
7) In Powershell, run the command: cmd /c "[FULL FILEPATH FROM STEP 5, INCLUDING .EXE]". (only one set of double quotes is needed)

By the way I built aq programming language called revolt. Check it out. 