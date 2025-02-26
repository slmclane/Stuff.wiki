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

|--|--|--|
|--|--|--|
| 2/24/25 | 1.5 hrs | set up ubuntu and started ruby/rails setup |
2/25/25 1.5 hrs - ruby/rails setup, mysql
bla