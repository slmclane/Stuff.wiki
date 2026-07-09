### Update each POS computer and server:

* `sudo apt update`
* `sudo apt upgrade -y`
* `sudo apt autoremove`

Navigate to dev folder as kpos user: `cd /home/Projects/kpos`
Get latest code and gems updates: `git pull`
Deploy to localhost: `cap production deploy`

### Error after deploying 
`/var/log/apache2/error.log`:
```
stringio 3.1.7 already activated, but Gemfile requires 3.2.0
```
Downgraded stringio in the gemfile. Unable to start application Because the kpos folder still used 3.2.0.
Passenger was loading a different Ruby/gem context than your CLI, mixing system and app gems.

APACHE2 should be configured to use the deploy user's ruby folder.

Fix: 
```
sudo nano /etc/apache2/sites-enabled/kpos.conf

Replace
PassengerDefaultRuby /home/deploy/.rbenv/shims/ruby
with
PassengerRuby /home/deploy/.rbenv/versions/3.4.2/bin/ruby
```

New error appeared: `Permissions denied on /home/kpos/.rbenv/versions/3.4.2/bin/ruby`
Added read permissions on other users on /home/kpos: `chmod o+x /home/kpos`

The application loads without getting an apache error. 

## Updating passenger from 6.0.27 to 6.1.16
apt update was failing with `NO_PUBKEY D870AB033FB45BD1`
```
sudo apt install -y ca-certificates gnupg curl
curl -fsSL https://oss-binaries.phusionpassenger.com/auto-software-signing-gpg-key.txt   | sudo gpg --dearmor -o /usr/share/keyrings/passenger.gpg
sudo nano /etc/apt/sources.list.d/passenger.list
```
Replace existing with `deb [signed-by=/usr/share/keyrings/passenger.gpg] https://oss-binaries.phusionpassenger.com/apt/passenger noble main`
```
sudo apt update
sudo gpg --keyserver keyserver.ubuntu.com --recv-keys D870AB033FB45BD1
sudo apt install --only-upgrade passenger libapache2-mod-passenger

```

### KPOS1 not getting an IP address
Could not SSH into KPOS1 remotely (or within network). Jasper reports server is also down. This is because KPOS1 wasn't getting an IP address, and its network interface is down.
* Checking routes from kposdb to kpos1 indicated that ens33 was the interface used by KPOS1.
* Since KPOS1 wasn't available over the network, we had to use the terminal in VMWare on Dan's computer in city hall.
* Enabled the ens33:
```
sudo ip link set ens33 up
ip addr show ens33
sudo netplan apply
```
* Created config file: `/etc/netplan/01-netcfg.yaml`. There was no netplan folder in /etc.
```
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
```
* After adding this file, KPOS1 was assigned 192.168.19.11, but other computers assign kpos1 to 192.168.19.10. After saving/rebooting, Dan's DHCP server assigned 192.168.19.10.
* KPOS1 is now available remotely, and the reports server is available and running. 