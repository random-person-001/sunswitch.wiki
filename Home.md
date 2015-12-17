Welcome to the sunswitch wiki!

Command line stuff included with sunswitch:
* sunswitch-background  -  run sunswitch in the background to check the NASA photos.  
  * Options:
     -  first positional argument can be used to specify an non-default initial delay time
  * Notes: 
     -  will quit if the setting to run in the background in the settings is set to false

![sunswitch-settings](blob:https%3A//drive.google.com/997c292e-8f87-4484-995d-57ae40c74206)
* sunswitch-settings  -  run the settings dialouge
  * Options:
    -  [none currently]
  * Notes:
    -  includes an option to preview new changes on the desktop
    -  future versions may support calling this with some arguments
    
* sunswitch  -  run a sunswitch something
  * Options:
    -  --background, . -b ..  run sunswitch-background, passing on the rest of the arguments
    -  --settings, ....... -s ..  run sunswitch-settings, passing on the rest of the arguments
    -  --help, ............ -h ..  display some help text
  * Notes:
    -  if no option is specified, --settings is assumed