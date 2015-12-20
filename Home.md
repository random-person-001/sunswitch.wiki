#Sunswitch
Welcome to the sunswitch wiki!

##About
Sunswitch is a program that changes your desktop to reflect the latest sweet photos of the sun from NASA's [SDO](http://sdo.gsfc.nasa.gov/mission/) satellite, like [these](http://sdo.gsfc.nasa.gov/data/)!  

##Screenshot
![Sunswitch settings dialogue](http://s23.postimg.org/mh1cz7kt7/sunswitchy2.png)
![sunswitch-settings](http://s9.postimg.org/c5dm18ny7/sunswitch_settings.png)

##Installation
After downloading the zip from here, you should navigate to the directory where you extracted 'sunswitch-master' to (probably Downloads) and run in the terminal (ctrl+alt+T):
>sudo chown -R root:root sunswitch-master

to change the file ownership, and then make it an installable debian package with:
>dpkg --build sunswitch-master

That's it!  Just open the sunswitch-master.deb package that was created and proceed onwards!
If you had problems trying to install or run sunswitch, you should make sure you have pip and cv2 installed.  In a terminal, type:
>sudo apt-get install python-pip

>pip install cv2

And try again.

##Command Line 
_(if you're interested)_
Command line stuff included with sunswitch:
###sunswitch-background
run sunswitch in the background to check the NASA photos.  
  * Options:
     -  first positional argument can be used to specify an non-default initial delay time
  * Notes: 
     -  will quit if the setting to run in the background in the settings is set to false

###sunswitch-settings
run the graphical settings dialouge
  * Options:
    -  [none currently]
  * Notes:
    -  includes an option to preview new changes on the desktop
    -  future versions may support calling this with some arguments
    
###sunswitch
run a sunswitch something
  * Options:
    -  --background, . -b ..  run sunswitch-background, passing on the rest of the arguments
    -  --settings, ....... -s ..  run sunswitch-settings, passing on the rest of the arguments
    -  --help, ............ -h ..  display some help text
  * Notes:
    -  if no option is specified, --settings is assumed

***
If you find any bugs, please report them.