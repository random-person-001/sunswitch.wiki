Welcome to the sunswitch wiki!

Command line stuff included with sunswitch:
* sunswitch-background  -  run sunswitch in the background to check the NASA photos.  
  * Options:
     -  first positional argument can be used to specify an non-default initial delay time
  * Notes: 
     -  will quit if the setting to run in the background in the settings is set to false

![sunswitch-settings](https://doc-0s-78-docs.googleusercontent.com/docs/securesc/mbp90kln8p0dicqdg69i9ojgpoi7uf2g/dbvp28gcrj02f1t2r1gdscli4cjtdcpc/1450310400000/12115195237059999525/12115195237059999525/0B9vOd8XOjwyBQlA3c2l6Y2VORjQ?e=download)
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