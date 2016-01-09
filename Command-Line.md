##Command Line Options
_(if you're interested)_

Using the command line with sunswitch is completely optional, because it comes with desktop launchers, but in case you need it:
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
 