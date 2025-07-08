Ran `bundle update`, accidentally updated all gems. The rails server can't run after doing this (puma error). Undid this by reverting changes on `gemfile.lock` and running `bundle pristine`. Updated figaro gem. Updated rake to 13.2.1 (was 13.0.1)

500 error on logout. Rails runs this query from `config/initializers/devise.rb:232` and crashes afterward.
```
SELECT timeclocks.* FROM timeclocks WHERE timeclocks.user_id = 908 AND timeclocks.out_at IS NULL AND timeclocks.location_id =
1 ORDER BY timeclocks.id DESC LIMIT 1;
```

which returns successfully. a POST error shows in browser console:
```
POST | http://127.0.0.1:3000/users/sign_out
500 Internal Server Error
```

The logout button points to `destroy_user_session_path`, which is this route:
```
destroy_user_session DELETE /users/sign_out(.:format) 
devise/sessions#destroy
```

Placed a byebug in devise.rb line 232 and manually ran the method in the console. Received an error: 
```
*** NoMethodError Exception: undefined method 'update_attributes' for an instance of Timeclock
```

Looked it up, the update_attributes method was replaced with 'update' in Rails 6.1.

Other instances of update_attributes:
* locations_controller.rb  line 67, update method
* services_controller.rb  line 101, update method
* users_controller line 60 - on updating a user's properties  
* transactions_controller line 535 - commented out

Attempted each of these update methods, each of them resulted in a crash. Resolved each by using the update method instead of update_attributes.

### Testing models and methods

Models:
*  charges               
*  daily_service_summary 
*  daily_summary - ask Marvin about this         
*  locations - can create, update, delete             
*  payments - need to run a payment              
*  print_logs            
*  roles                 
*  schema_migrations     
*  services - can create, update, delete              
*  timeclocks - update successfully            
*  transactions - need to test payment          
*  users - can create, update, delete          
*  zipinfo


Marvin's Kiosk Setup
- [x] Ubuntu Desktop 20.04
- [x] Change the hostname
- [x] Install `ssh curl git nmap wget apache2 libmysqlclient-dev nodejs mailutils`
- [x] Copy over authorized_keys, id_rsa, and id_rsa.pub into your ~/.ssh directory, and chmod them.
- [x] Copy over an existing deploy user's authorized_keys, id_rsa, and id_rsa.pub
- [x] Copy VirtualHost to /etc/apache2/sites-available/kpos.conf.
- [x] Copy the kpos.key file from /etc/ssl/private
- [x] Copy the kpos*.crt files from /usr/local/share/ca-certificates from kposdb and update the certificates 
- [x] Comment out the Listen 80 line in this apache2 conf file
- [x] Install phusion passenger: https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/standalone/install/oss/noble.html
- [x] Install the latest version of ruby
- [x] Install bundler
- [x] Install google-chrome
- [x] Enable the kpos site and restart apache
- [x] `mkdir -p /var/webapps/kpos/shared/config`
- [x] sudo chown -R deploy:deploy /var/webapps
- [x] Copy files in the /var/kpos/shared/config 
- [x] Make sure the database.yml points to the ip of kposdb
- [x] deploy the app locally
- [ ] Set up a kiosk desktop mode
- [x] Create cashier user
- [ ] Enable automatic login for the cashier
- [ ] Disable screen blanking 
- [ ] import the /usr/local/share/ca-certificates/kpos-ca.crt
- [x] Install postfix. 
- [x] Add the logrotate entry

Copy over authorized_keys, id_rsa, and id_rsa.pub into your ~/.ssh directory, and chmod them.
Copy over an existing deploy user's authorized_keys, id_rsa, and id_rsa.pub
* kpos1 ~/.ssh contains authorized_keys, id_rsa, and id_rsa.pub (files modified 2015-2017)
* kposdb ~/.ssh contains authorized_keys, id_rsa, and id_rsa.pub (files modified 2020)
* Will probably have an easier time copying from kpos1, files are likely identical

Copy VirtualHost to /etc/apache2/sites-available/kpos.conf.
* Most of the file is within virtualhost, but the 2nd line references ruby 2.5.5. Need to compare with my conf file (if any). Might come from passenger?


Copy the kpos.key file from /etc/ssl/private on kposdb
* can only enter folder as root user

Copy the kpos*.crt files from /usr/local/share/ca-certificates
* On kposdb, kpos-ca.crt and kpos.crt are present. Need to scp these over.

Had to copy kpos.pem and kpos-ca.pem for apache2 to start. Installed apache2 libmysqlclient-dev mailutils individually. Copied over apache2 config file, made it point to ruby path for rbenv in deploy's home folder (got path from `which ruby`). Enabled apache2 site, app is accessible from `https://kpos5`. Need to set up kiosk mode.

https://chatgpt.com/share/6828f1ee-59f0-8000-9554-9749465a1a06

Marvin call
* Connect to kposdb: can have kposdb entry in /etc/hosts file, but database.yml can also show the IP addr for kposdb.
* Try running transactions on the old boxes after the new ones are set up. Might need different device/host names to avoid conflicts
* Successfully ran a transaction by manually entering my card info.
* Updating gems is a good idea, run rails migration guide to update code for new rails. Gems should 

Pre-connect to network tasks
* kiosk mode
* auto-login cashier
* import certs as cashier

Post-connect to network tasks
* Verify connection to kposdb - all db queries should be applied there and not locally when running production env
* test postfix: echo 'test message hello' | mailx -s 'test subject' strykermclane@gmail.com
* clone disk image to other servers
* run setup script so that new hostnames are applied

Ask Dan
* IP address of kposdb - 192.168.19.13?
* public IP for video camera
* Authorize.net sandbox account/credentials, need to reactivate
* snapshot of kposdb
* run jasper report
* ask for CC reader, zebra printer, cash drawer? 

warnings:
WARNING: Use strings for Figaro configuration. ["admin", "cashier"] was converted to "[\"admin\", \"cashier\"]".
WARNING: Use strings for Figaro configuration. 1 was converted to "1".
WARNING: Use strings for Figaro configuration. true was converted to "true".
All come from application.yml

Installed postfix. Checked config on kposch with `sudo dpkg-reconfigure postfix` and replicated it:
* Mode: Satellite
* Mail name: kpos5.ci.kenai.ak.us
* SMTP Relay Host: 192.168.20.103 - does this point to mail.kenai.city?
* Recipient for root and postmaster mail:  blank
* Other destinations to accept mail for: kpos5.ci.kenai.ak.us, kpos5, localhost.ci.kenai.ak.us, localhost, localhost.localdomain
* Force synchronous updates on mail queue? No
* All other settings use default.

Created cashier user with same pass as deploy. Enabled auto login.

Followed this guide to enable the auto-kiosk on startup: https://pimylifeup.com/ubuntu-chromium-kiosk/
* Created new file /lib/systemd/system/kiosk.service that autostarts Chromium as the cashier.
* The guide runs a script to change chromium config, but that doesn't work because the path to chromium config is wrong, because I installed it from the app center it is installed as a snap, which I can't find the config for. 
* checked service logs with `journalctl -u kiosk`


Apache stopped working for some reason. Passenger does not appear to be running, added these lines to kpos.conf and restarted apache:

```
                PassengerEnabled on
                PassengerAppEnv production
                RailsEnv production
```

Regenerated the cert:
```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/kpos.key \
  -out /etc/ssl/certs/kpos.pem \
  -subj "/CN=localhost"
```

Turns out the issue was caused by me changing the database connection information in config/database.yml. When connected to the city's network, it should use kposdb as the database server. When testing locally, it should use localhost for the db.

database.yml:
```
production:
  adapter: mysql2
  encoding: utf8
  database: kpos
  host: localhost #change this to 192.168.19.13 after connecting to city network.
  port: 3306
```

Changed this and restarted apache with `sudo systemctl restart apache2`

Useful commands:
* 
* rails_env=production bin/rails console
* systemctl restart apache2


Enabled kiosk auto-start with sudo systemctl enable kiosk.

Testing at Kenai.city:
* Magtek card reader doesn't work - need to copy config from old box.
  * Ran `gem install libusb magtek_card_reader` in project folder and also /var/webapps/kpos/current.
  * Ran `sudo apt-get install libusb-1.0-0-dev`.
  * Added /etc/udev/rules.d/90-usbpermission.rules
  * Added kpos and cashier user to plugdev group.
* Successfully connected to kposdb by making these changes:
  * Added line to /etc/hosts: `192.168.19.13 kposdb`
  * Modified database.yml: under production: `host: kposdb` 
* Attempted to test postfix, installed mailutils. Ran test command, didn't receive an email. 
* Video cameras aren't available yet and the printer isn't available either.  


Enabling license plate video
Got ips for cameras:
NB east
NB west
Sb cannery

Camera feeds didn't work on production due to mixed content error. Created proxy in apache2 config to allow the content.

```
Sudo a2enmod proxy, proxy_http, headers

Kpos.conf, added to virtual host blocks:
# Proxy IP camera MJPEG stream to browser-safe HTTPS
ProxyPass        /camera-feed http://10.0.0.1/mjpg/video.mjpg
ProxyPassReverse /camera-feed http://10.0.0.1/mjpg/video.mjpg

# Optional: Increase timeout for video streaming
ProxyTimeout 300

# Optional: Prevent caching of live stream
<Location "/camera-feed">
    Header set Cache-Control "no-cache, no-store, must-revalidate"
    Header set Pragma "no-cache"
    Header set Expires 0
</Location>

```

Didn't add optional stuff. Need to repeat this at SB.