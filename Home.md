#Sunswitch
Welcome to the sunswitch wiki!

##About
Sunswitch is a program that changes your desktop to reflect the latest photos of the sun from NASA's [SDO](http://sdo.gsfc.nasa.gov/mission/) satellite, like [these](http://sdo.gsfc.nasa.gov/data/)!  

##Screenshot
![sunswitch-settings](http://s9.postimg.org/c5dm18ny7/sunswitch_settings.png)

##Installation
After downloading the zip, you should navigate to the directory 'sunswitch-master' is in (probably Downloads) and run:
>sudo chown -R root:root sunswitch-master

to change the file ownership, and then make it an installable debian package with:
>dpkg --build sunswitch-master

That's it!  Just open the sunswitch-master.deb package that was created and proceed onwards!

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
run the settings dialouge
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

Installing sunswitch from a git-cloned repository and building the package will install an extranious file named ".git" into your root directory.  Sorry.