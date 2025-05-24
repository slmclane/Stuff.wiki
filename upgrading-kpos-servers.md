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

removing old kernels

After upgrade to 20, there is 87% usage on /boot. This will probably fill up during the next dist upgrade. Installed GParted, there is 72 GB free on the root partition. However, I can't shrink this partition while SSH'd in. 4.15.0-213 is the current kernel in use. There are 2 other installed kernels present:

`dpkg -l | grep linux-image`:
```
ii  linux-image-3.5.0-54-generic  
ii  linux-image-4.15.0-213-generic 
ii  linux-image-5.4.0-212-generic  
```

Last time I tried purging unused kernels, I purged everything before 4.15. This caused a kernel error and the system needed to be restored. Opted instead to remove 5.4, since a newer kernel will probably be installed in the next dist upgrade. 

Ran `sudo apt purge linux-image-5.4.0-212-generic`. This freed 60 MB from the boot partition. Ran autoremove and autoclean. Need to ask Dan to reboot and make sure it comes back up before carrying out further upgrades. 

prompted to update /etc/pam.d/su - opted N
openssl - opted n
cups-browsed opted n

finished upgrade to ubuntu 22

reboot required
openssl opted n
sshd_config pink screen - kept current version
cups-browsed opted n

finished upgrade to 24, ran autoremove

Dan asked to make sure open-vm-tools is installed. `open-vm-tools` command not found. Checked `vmware-toolbox-cmd -v`, got 9.2.3.21136 (build-1031360)
Ran `apt-get open-vm-tools`. 

On install, was prompted to update:
*  `Configuration file '/etc/vmware-tools/poweroff-vm-default'` and 
* `poweron-vm-default`, `resume-vm-default`, 
* `/etc/vmware-tools/scripts/vmware/network`, 
* /etc/vmware-tools/statechange.subr, 
* /etc/vmware-tools/suspend-vm-default, . 
Opted Y for each one. Install seemed to complete, but not all configs were updated due to mysql errors. Need to troubleshoot.

```
dpkg: error processing package mysql-server (--configure):
2025-04-16T05:30:26.782406Z 0 [ERROR] [MY-010946] [Server] Failed to start mysqld daemon. Check mysqld error log.
Job for mysql.service failed because the control process exited with error code.
See "systemctl status mysql.service" and "journalctl -xeu mysql.service" for details.
      Error: 38 (Function not implemented)
        CPU: 1.216s
    Process: 219864 ExecStartPre=/usr/share/mysql/mysql-systemd-start pre (code=exited, status=0/SUCCESS)
    Process: 219873 ExecStart=/usr/sbin/mysqld (code=exited, status=1/FAILURE)
```

open-vm-tools still returns command not found, but `vmware-toolbox-cmd -v` was upgraded to `12.4.5.49651 (build-23787635)`

kposdb: Checked `vmware-toolbox-cmd -v`, got 11.3.0.29534 (build-18090558)

MySQL keeps failing to restart on kpos1. Checked mysql logs with `tail -n 50 /var/log/mysql/error.log`: `error: unknown variable 'query_cache_limit=1M'.`

Removed these lines from config file `etc/mysql/my.cnf`:
```
# * Query Cache Configuration
#
# 
query_cache_limit      = 1M
query_cache_size      = 16M
```

MySQL is usable on kposch.

Need to check these programs for updates and maybe back up config files:

- [ ] openssl - Backed up to /etc/ssh/sshd_config amd ssh_config smclane folder. Files ware updated on 2/11/2025 and 3/19/2025.
- [ ] cups-browsed - config file has 2 actual uncommented lines. Will see if there are any issues. May need to upgrade on kposdb.
- [ ] etckeeper - Ignoring since etckeeper was installed right before OS upgrades
- [ ] openssh-server: Backed up to /etc/ssl/openssl smclane folder. File was updated on 7/10/2017.
- [ ] /etc/pam.d/su - Backed up su to smclane folder. File was updated 5/27/2015.

Ask Dan if he uses zabbix:

```
W: http://repo.zabbix.com/zabbix/2.4/ubuntu/dists/trusty/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
W: An error occurred during the signature verification. The repository is not updated and the previous index files will be used. GPG error: http://repo.zabbix.com/zabbix/2.4/ubuntu trusty InRelease: The following signatures were invalid:
```

kposch is on Ubuntu 24.10, ran `sudo apt-get dist-upgrade`. Upgrade seems to fail, can't connect to google IP. Might not need to upgrade. 

kposdb is on Ubuntu 20.04, rebooted. 

Ask Marvin: What compatibility issues with db server, how to start rails server on boot, kiosk mode?

updated kposdb
sudo apt-get install --reinstall google-chrome-stable
sudo apt update
sudo apt upgrade
need to: back up mysqld.cnf then sudo apt dist-upgrade

Prompted to update configuration file '/etc/mysql/mysql.conf.d/mysqld.cnf', opted to keep current file. 

Upgraded to ubuntu 22 successfully. 

Started upgrade to ubuntu 24. Got prompted to update configuration file '/etc/apache2/ports.conf' Opted to keep current file. 

diff:
```
--- /etc/apache2/ports.conf     2020-06-10 10:25:30.487152068 -0800
+++ /etc/apache2/ports.conf.dpkg-new    2024-03-18 04:35:36.000000000 -0800
@@ -2,7 +2,7 @@
 # have to change the VirtualHost statement in
 # /etc/apache2/sites-enabled/000-default.conf
 
-#Listen 80
+Listen 80
 
 <IfModule ssl_module>
        Listen 443
@@ -11,5 +11,3 @@
 <IfModule mod_gnutls.c>
        Listen 443
 </IfModule>
-
-# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```

Got prompted to update configuration file '/etc/fwupd/fwupd.conf', opted to keep current version.

Successfully upgraded to ubuntu 24, mysql console starts successfully.
<hr>

3/27/25 0.5 hrs updated kposch to ubuntu 20
4/3/2025 0.25 ran autoremove and cleared space in boot. 
4/7 0.25 upgraded to ubuntu 20 again
4/11 0.25 upgraded to ubuntu 22
4/14 0.5 upgraded to 24, troubleshoot deploy
4/15 0.25, upgraded open-vm-tools
