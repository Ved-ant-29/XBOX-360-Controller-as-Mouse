XBOX Controller as Mouse\
Use an Xbox 360 controller as a mouse on Windows. Starts at login, works in admin apps, and pauses automatically during games.

**Features:-**\
Left stick : move cursor\
A : left click equivalent (press twice quickly = double click / open, can also hold to drag files)\
B : right click equivalent\
LT : Delete key\
Right stick : scroll (up/down and left/right)\

**Please follow these simple steps:-**\
1) Install Python (3.8 or latest) from official website -> https://www.python.org/downloads/
2) Turn off following things:
    a) Windows Setting > Gaming > XBOX Mode (disable all options)
    b) Windows Setting > Gaming > Game Bar (disable all options)
3) On the GitHub page, click the green Code button, then Download both rar files, and unzip both folders.
4) Place the Tools folder in -> C:\
5) Place the XboxMouse folder in -> C:\Program Files
6) After pasting, go inside the XboxMouse folder, right click anywhere and open terminal (cmd for that location is also ok!)
7) Inside terminal, run -> python xbox_mouse.py --install (click YES to whatever pops up!)
8) Restart your PC, DONE !!!!!!!!!!!!!!! PLUG AND TEST IT OUT !!!!!!!!!!!!!!!!


**To Uninstall:-**\
Go inside the XboxMouse folder, right click anywhere and open terminal and run-> python xbox_mouse.py --uninstall (click YES to whatever pops up!)

**To change any feature speed/invertion/operation:-**\
Change numbers of variable in settings comment of the code from xbox_mouse.py file.
again run-> python xbox_mouse.py --install in XboxMouse folder
Restart pc agin


**License:-**
MIT. See LICENSE.
"Xbox" is a trademark of Microsoft. This project is not affiliated with or endorsed by Microsoft. A Hobby based Project.
