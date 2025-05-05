Installed Ubuntu 24.04.01

Followed this guide to install ruby/rails: https://gorails.com/setup/ubuntu/24.04

Installed mise with apt-get:
```
sudo apt update -y && sudo apt install -y gpg sudo wget curl
sudo install -dm 755 /etc/apt/keyrings
wget -qO - https://mise.jdx.dev/gpg-key.pub | gpg --dearmor | sudo tee /etc/apt/keyrings/mise-archive-keyring.gpg 1> /dev/null
echo "deb [signed-by=/etc/apt/keyrings/mise-archive-keyring.gpg arch=amd64] https://mise.jdx.dev/deb stable main" | sudo tee /etc/apt/sources.list.d/mise.list
sudo apt update
sudo apt install -y mise
```
Experienced an issue with activating mise:
`echo 'eval "$(~/.local/bin/mise activate)"' >> ~/.bashrc` fails because `mise activate` is not in the `bin` folder.

Resolved this by changing it to echo `'eval "$(mise activate)"' >> ~/.bashrc`. Running `mise dr` indicates that mise was activated successfully. 

open mysql console as root@localhost: `sudo mysql`

Successfully cloned kpos and ran bundle install. Had to manually install sqlite for bundle install to finish.

`gem install sqlite3 -v '1.4.2' --source 'https://rubygems.org/'`

Created kpos user and kpos database in mysql. Unable to run rails db:migrate due to an error:

```
Directly inheriting from ActiveRecord::Migration is not supported. Please specify the Rails release the migration was written for:
```

Need to see how I set it up on my VM on my old computer and get database backup. 


Manually changed migration files in my old VM to specify rails version.

Attempted to migrate, got an error saying indexes already exist. Commented out line in the error, dropped DB and remade DB with these commands:
* ran `rails db:migrate` - got error
* commented out line in error
* ran `bin/rails db:environment:set RAILS_ENV=development`
* ran `rails db:drop`
* in mysql, created kpos db `create database kpos;`
* in mysql, granted permissions to kpos user `grant all on kpos.* to 'kpos'@'localhost';`
* re-ran `rails db:migrate`

Did this for each index that caused an error. Listed below:

```
ArgumentError: Index name 'index_transactions_on_location_id' on table 'transactions' already exists
/home/kpos/Projects/kpos/db/migrate/20130325071310_create_transactions.rb:15:in `change'

ArgumentError: Index name 'index_transactions_on_user_id' on table 'transactions' already exists
/home/kpos/Projects/kpos/db/migrate/20130325071310_create_transactions.rb:14:in `change'

ArgumentError: Index name 'index_services_on_location_id' on table 'services' already exists
/home/kpos/Projects/kpos/db/migrate/20130324063026_create_services.rb:20:in `change'

ArgumentError: Index name 'index_charges_on_transaction_id' on table 'charges' already exists
/home/kpos/Projects/kpos/db/migrate/20130325072115_create_charges.rb:15:in `change'

ArgumentError: Index name 'index_charges_on_service_id' on table 'charges' already exists
/home/kpos/Projects/kpos/db/migrate/20130325072115_create_charges.rb:16:in `change'

ArgumentError: Index name 'index_payments_on_transaction_id' on table 'payments' already exists
/home/kpos/Projects/kpos/db/migrate/20130325073243_create_payments.rb:11:in `change'

ArgumentError: Index name 'index_timeclocks_on_user_id' on table 'timeclocks' already exists
/home/kpos/Projects/kpos/db/migrate/20150605190844_create_timeclocks.rb:11:in `change'

ArgumentError: Index name 'index_timeclocks_on_location_id' on table 'timeclocks' already exists
/home/kpos/Projects/kpos/db/migrate/20150605190844_create_timeclocks.rb:12:in `change'
```

Successfully got kpos running locally on new server. Need to migrate old database from kposdb and deploy to new server. Also need to upgrade ruby and rails for this application. 

Import old database

Obtained backup kpos080124 from kposdb. Received an error when running import command:

>ERROR 1419 (HY000) at line 510: You do not have the SUPER privilege and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)

Fixed by setting variable in mysql

`mysql> SET GLOBAL log_bin_trust_function_creators = 1;` 

Successfully ran application on localhost. Received an error after logging in, the `timing_stats` sql query fails due to a syntax error. Fixed this by removing the call to it on the navbar: 

navigation.html.erb:
```
        <%# <span class="navbar-text">
          <%= timing_stats(current_user.id, ENV["MY_LOCATION"]) %>
        <%# </span> %>
```

Updated ruby and rails in the gemfile. Had to update these gems to start the server:
* jbuilder 2.13.0 (was 2.10.0)
* spring-watcher-listen 2.1.0 (was 2.0.1) - also updated spring to 4.0
* devise 4.9.4 (was 4.7.2)
* bootsnap 1.18.4 (was 1.4.6)
* listen 3.9.0 (was 3.0.8)
* capistrano 3.19.2 (was 3.8.2)

Attempted a deploy to staging. Initially failed because `/var/webapps` didn't exist. Created the folder manually and gave deploy account permissions. Staging deploy stopped due to another error: ` ERROR linked file /var/webapps/kpos/shared/config/database.yml does not exist on localhost`

Need to check the file on the production server and consider copying it to local computer.

Copied database.yml, application.yml and master.key from kposdb to dipnet5.

Attempted deploy, rvm was not found. Commented out require capistrano-rvm in capfile. There isn't a check for ruby version during deploy process now. 

Attempted deploy again, bundle was not found. This is because ruby isn't installed for the deploy user. running `which ruby` shows that it runs from the kpos user's folder. On kposdb, which ruby returns a location in the usr folder.

installed ruby 3.4.2 via mise as the deploy user. Consider switching to rbenv. 

uninstalled ruby and installed rbenv with ruby 3.4.2. Logged in as deploy and installed rbenv and ruby. Still can't deploy to localhost as kpos due to outdated ssh gems (fixed) and Net::SSH::HostKeyMismatch:. Need to either remake my key or ask Marvin how he deployed kpos. Ask if he deployed to kposdb first and did individual deploys for each server, etc.

Ran these commands to try to reolve key error:
```
ssh-keygen -R localhost
ssh-keygen -R ::1

ssh-keyscan -H localhost >> ~/.ssh/known_hosts
ssh-keyscan -H ::1 >> ~/.ssh/known_hosts

Check known hosts: cat ~/.ssh/known_hosts
```

also ssh'd into localhost to accept fingerprint: `ssh 127.0.0.1`

got a different error after attempting deploy:
```
NotImplementedError: unsupported key type `ssh-ed25519' (NotImplementedError)
net-ssh requires the following gems for ed25519 support:
 * ed25519 (>= 1.2, < 2.0)
 * bcrypt_pbkdf (>= 1.0, < 2.0)
See https://github.com/net-ssh/net-ssh/issues/565 for more information
Gem::MissingSpecError : "Could not find 'ed25519' (~> 1.2) among 241 total gem(s)
```

Added missing gems to gemfile, also added capistrano-rbenv to replace capsitran-rvm. Changed capfile too. Deploy failed again because ruby is not running on the deploy account. Set local ruby version with rbenv. Added lines to deploy file to ignore deprecated flags. Deploy is still failing due to spellcheckers error. Attempted to run bundle install on the latest deployed folder, bundler and ruby are using the version on the master branch. Manually copied gemfile from dev folder and ran bundle install, it started installing gems. Rails seems to be running the old version. Need to push code and try again.

Pushed code and deployed branch, got an error saying that there was no javascript runtime. Installed nodejs with apt install nodejs. Got another error on deploy saying my gems can't be found. SSHd as deploy user and ran bundle install in the latest release folder in webapps. Got another error from uglifier. Updated uglifier gem and changed environments/production.rb to use `config.assets.js_compressor = Uglifier.new(harmony: true)`. Deploy failed again due to the merchant gem not including rexml anymore. Added rexml to gemfile. Deploy still doesn't work due to an issue with uglifier. Need to switch from uglifier to terser or something. 

Deploy fails during assets precompile. Test with `RAILS_ENV=production bundle exec rake assets:precompile`. Switched from ug to terser. Ran npm init in kpos root folder. Installed esline and used it to find javascript errors. Would these work in ES5 not ES6?

```
/home/kpos/Projects/kpos/app/assets/javascripts/application.js
  23:1  error  '$' is not defined  no-undef

/home/kpos/Projects/kpos/app/assets/javascripts/cable.js
  11:3   error  'App' is not defined          no-undef
  11:15  error  'ActionCable' is not defined  no-undef

/home/kpos/Projects/kpos/app/assets/javascripts/services.js
  1:1  error  '$' is not defined  no-undef
  2:3  error  '$' is not defined  no-undef

/home/kpos/Projects/kpos/app/assets/javascripts/users.js
  2:3  error  '$' is not defined  no-undef
  3:5  error  '$' is not defined  no-undef
  7:1  error  '$' is not defined  no-undef
  8:1  error  '$' is not defined  no-undef

✖ 9 problems (9 errors, 0 warnings)

```

Examined errors, they may be caused by my eslint config and every fix I looked at resulted in ignoring the errors, which wouldn't fix the asset precompile. Main error is `TypeError: Cannot read property 'version' of undefined`. Downgraded execJS gem from 2.10 to 2.7, asset precompile seems to complete now. Need to try redeploying. 

Redeploying still failed. Updated mysql2 gem to latest, then added kposch to /etc/hosts file. Deploy finished successfully. Unable to start the rails server. Need to see how this gets automatically started on the other machines. 

Fixed server issues by manually copying bin and config folders, Gemfile from Projects folder. Ran bundle install from the /var/webapps/kpos/shared directory, gems were installed. Now I can start the server, but navigating there shows that styles have not been applied. 

The styles issue was not indicated in the production log, but an error appeared in the browser console: `cannot GET public/assets/application<digest>.css/js`. This indicates that the precompiled assets for css and js are not accessible. Upgraded rails-sass gem, the sass gem was deprecated. Installed sass to npm. Also installed sass-embedded gem, none of these steps fixed styles after committing/pushing/deploying. Checked permissions on kposdb, deploy has read permissions on all kpos files in /var/webapps and this matches the permissions on kposdb. Ran chmod 755 to grant execute permissions for deploy on the assets folder. Styles worked after doing this. The favicon still can't be found. The favicon file appears to be empty, created a new icon and committed. The new icon was added to /var/webapps, but it still can't be found on the production application.

|--|--|--|
|--|--|--|
| 2/24/25 | 1.5 hrs | set up ubuntu and started ruby/rails setup 
2/25/25 | 1.5 hrs | ruby/rails setup, mysql 
2/27/25 | 0.25 hrs | checked old VM for kpos changes 
3/1/25 | 1 hrs | checked other old VM, fixed db migration 
|3/2/25|0.5 hrs| backed up database from other dev vm|
|3/5/25|0.75 hrs|backed up db from kposdb, imported db backup|
|3/9/25|1.5 hrs|updated ruby, rails and dependent gems. Attempted deploy to localhost on dipnet5 computer|
|3/14/25|1.5 hrs|troubleshoot local deploy|
|3/17/25|0.5 hrs|troubleshoot local deploy|
|3/19/25|1 hrs|updated kposch to ubuntu 16|
|3/22/25|2 hrs|updated kposch to ubuntu 18, troubleshoot deploy|
|3/24/25|0.75 hrs|troubleshoot deploy|
|3/27/25|.5 hrs|updated kposch to ubuntu 20|
|4/1/25|.5 hrs|deploy, set up npm|
|4/9/25|.25 hrs|removed old kernels from kposch|
|4/11/25|.5 hrs|upgraded kposch to ubuntu 24|
|4/15/25|.25 hrs|upgraded open-vm-tools on kposch|
|4/16/25|.75 hrs|fixed asset precompile on kpos5|
|4/22/25|1.25 hrs|fixed deploy on kpos5|
|5/3/25|0.25 hrs|troubleshoot styles|
|5/4/25|2 hrs|fix styles, troubleshoot mysql|
|--|--|--|