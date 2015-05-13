### General

Currently, some help is needed converting the old Upstart/SysV xboxdrv service files we have, into systemd service files. Work has begun on this, but verification and testing are very welcome. For information on writing service files, please see resources below.

[Blogspot](http://patrakov.blogspot.com/2011/01/writing-systemd-service-files.html)
[Arch LInux VN.org](http://archlinuxvn.org/doc/systemd/lennart_sysV_to_systemd/)

You will need two files: the script and the "service" file. Let's say your script is called xboxdrv. Place your script in /usr/lib/systemd/scripts, make it executable. Then create a new service file in /usr/lib/systemd/system (a plain text file, let's call it xboxdrv.service). So this is the location of your files:

* The script: `/usr/lib/systemd/scripts/xboxdrv`
* The service: `/usr/lib/systemd/system/xboxdrv.service`
