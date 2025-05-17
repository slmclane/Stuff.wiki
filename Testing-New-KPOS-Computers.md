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

- [ ] Ubuntu Desktop 20.04
- [ ] Change the hostname
- [ ] Copy over authorized_keys, id_rsa, and id_rsa.pub into your ~/.ssh directory, and chmod them.
- [ ] Comment out the Listen 80 line in this apache2 conf file
- [ ] Install phusion passenger 
- [ ] Install the latest version of ruby
- [ ] Install bundler
- [ ] Copy over an existing deploy user's authorized_keys, id_rsa, and id_rsa.pub
- [ ] Install google-chrome
- [ ] Copy VirtualHost to /etc/apache2/sites-available/kpos.conf.
- [ ] Enable the kpos site and restart apache
- [ ] `mkdir -p /var/webapps/kpos/shared/config`
- [ ] sudo chown -R deploy:deploy /var/webapps
- [ ] Copy the kpos*.crt files from /usr/local/share/ca-certificates from one machine to this new vm and update the certificates 
- [ ] Copy the kpos.key file from /etc/ssl/private
- [ ] Copy files in the /var/kpos/shared/config 
- [ ] Make sure the database.yml points to the ip of kposdb
- [ ] deploy the app locally
- [ ] Set up a kiosk desktop mode
- [ ] Enable automatic login for the cashier
- [ ] Disable screen blanking 
- [ ] import the /usr/local/share/ca-certificates/kpos-ca.crt
- [ ] Install postfix. 
- [ ] Add the logrotate entry