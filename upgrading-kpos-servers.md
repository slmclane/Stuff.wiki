https://unix.stackexchange.com/questions/750586/is-there-a-path-to-upgrade-an-old-ubuntu-14-04-6-lts

changed archive to old-versions, caused 404 errors on update, reverted back to archive.

ran `apt-get dist-upgrade`, waiting to complete. should be on ubuntu 16 when done. 

upgrade to ubuntu 16 complete. Repeated process with 18. Got some warnings but the upgrade completed. Reboot is required. Attempted `sudo reboot` but got an error: `System has not been booted with systemd as init system (PID 1). Can't operate.` 

Updated sources.list to prepare for ubuntu 10 focal. Need to ask Dan to restart VM.

Dan restarted VM but I can't ping. Need to ask him to make sure kposch is connected to the internet and if he can access it on the network.

updated to ubuntu 20. Had to comment out zabbix repo from sources.list.d because it was preventing the apt-get update from proceeding. Started to update to 22, but /boot ran out of available space. Attempted to delete old kernels, but all but one have dependencies that prevent them from being deleted. 

https://help.ubuntu.com/community/RemoveOldKernels

Can't SSH into kposch. Terminus shows that the connection was established but `closed with error: end of file`. SSHing from command line shows `kex_exchange_identification: read: Connection reset by peer`. 

Dan restored to a snapshot from 3/25 and now I can SSH in. Ubuntu is version 18, but sources.list shows focal instead of bionic. Ran `sudo apt-get autoremove`. Was prompted to update config files for openssl, cups-browser and etckeeper, opted to not update. Got pink screen for configuring openssh-server, selected keep local version currently installed. A restart is required, need to ask Dan to reboot.

rebooted and started dist upgrade. Got conf update prompts for openssl (n). sysctl (y), cups-browsed (n), etckeeper (y). Upgraded to 20 and ran autoremove.

3/27/25 0.5 hrs updated kposch to ubuntu 20
4/3/2025 0.25 ran autoremove and cleared space in boot. 
4/7 0.25 upgraded to ubuntu 20 again