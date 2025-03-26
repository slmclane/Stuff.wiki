https://unix.stackexchange.com/questions/750586/is-there-a-path-to-upgrade-an-old-ubuntu-14-04-6-lts

changed archive to old-versions, caused 404 errors on update, reverted back to archive.

ran `apt-get dist-upgrade`, waiting to complete. should be on ubuntu 16 when done. 

upgrade to ubuntu 16 complete. Repeated process with 18. Got some warnings but the upgrade completed. Reboot is required. Attempted `sudo reboot` but got an error: `System has not been booted with systemd as init system (PID 1). Can't operate.` 

Updated sources.list to prepare for ubuntu 10 focal. Need to ask Dan to restart VM.

Dan restarted VM but I can't ping. Need to ask him to make sure kposch is connected to the internet and if he can access it on the network.