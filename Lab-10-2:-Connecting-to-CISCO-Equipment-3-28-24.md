### Overview
In this lab, we used [[PuTTY]] to connect, configure, and set up a CISCO Router. We first connected the CISCO router to the computer manually with the USB to Serial Console Cable. We then connected the device by opening [[PuTTY]], changing the Connection Type to Serial, and changing the COM port to the USB port that the router is connected to. Second, we took a picture of the commands in exec mode and config mode. Third, we entered terminal config and changed the hostname on the router to NET150-JH and took a picture of it. Fourth we entered interface fastEathernet and entered the [[IP address]] 192.168.3.133 with a [[subnet mask]] of 255.255.255.0, and of course, we screenshotted this as well. Fifth, we deleted the host name with the [[no]] command. Sixth, we saved the config with the [[copy run start]] command. Lastly, after reloading the machine we ensured the IP was saved, screenshotted it, and deleted the [[IP address]] for the next user.


### Commands
* [[enable]] - enters Privileged mode
* [[?]] - if typed when entering a command, the computer will give the prompts for the current commands input
* [[config]] - the configure command for CISCO routers, config t will enter config mode
* [[show run]] - shows the current run configuration
* [[no]] - deletes the next inputted command from the config items list
* [[copy run start]] - saves the current router config to startup
* [[reload]] - reloads the CISCO router (restarts the machine)

### Notes
* When attempting a command, pressing the tab key will autocomplete to the first available command that matches the prefix.
* To enter config mode, you need to type configure terminal or config t
* To show the current configuration, write the command [[show run]] while in config mode
* To delete something from the configured items, use the command [[no]] at the beginning of writing the command you want deleted.
* To save the current configuration, write [[copy run start]], this will copy the running configuration to the startup configuration
* To reset a CISCO device, write erase into the console. The router will give a prompt asking to confirm. Hitting enter and waiting for the process to complete will reset the router.
How to restart/reload a cisco device

### Problems
We first grabbed a switch instead of a router, which made setting up the router very difficult. Then we managed to obtain a router that didn't work. Finally we managed do get a working router to work with.