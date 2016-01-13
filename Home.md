#Sunswitch
Welcome to the sunswitch wiki!      
      
##About
Sunswitch is a program that changes your desktop to reflect the latest sweet photos of the sun from NASA's [SDO](http://sdo.gsfc.nasa.gov/mission/) satellite, like [these](http://sdo.gsfc.nasa.gov/data/)!  

##Screenshots
(also see the [Gallery](https://github.com/random-person-001/sunswitch/wiki/Gallery))
![Sunswitch settings dialogue](http://s23.postimg.org/mh1cz7kt7/sunswitchy2.png)
![sunswitch-settings](http://s9.postimg.org/c5dm18ny7/sunswitch_settings.png)

##Installation
After downloading the zip from here, you should navigate to the directory where you extracted 'sunswitch-master' to (probably Downloads) and run in the terminal (ctrl+alt+T):

`sudo chown -R root:root sunswitch-master`

to change the file ownership, and then make it an installable debian package with:

`dpkg --build sunswitch-master`

That's it!  Just open the sunswitch-master.deb package that was created and proceed onwards!

### If You Had Problems...
If you had problems trying to install or run sunswitch, you should make sure you have pip and cv2 installed.  In a terminal, type:

`sudo apt-get install python-opencv python-pip`

You can also then try:

`pip install cv2`

And try the dpkg build again.


***
 [Here](https://github.com/random-person-001/sunswitch/wiki/Command-Line) are the command line options if you want.   

If you find any bugs, please report them.