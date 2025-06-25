/etc/hosts

```
27.0.0.1 localhost kpos5
# 127.0.0.1 localhost
# 127.0.1.1 kpos5
# 127.0.0.1 kposch.local kpos5.kenai.city
192.168.19.13 kposdb

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

```

/etc/apache2/sites-enabled/kpos.conf

```
ServerName kpos5
```

/etc/postfix/main.cf
```
myhostname = kpos5.home.local
mydestination = kpos5.home.local, kpos5, localhost.localdomain, localhost
```

/var/webapps/kpos/shared/config/application.yml
```
MY_LOCATION: "1"
```

/lib/systemd/system/kiosk.service
```
ExecStart=/usr/bin/chromium-browser https://kpos5 -noerrdialogs --disable-infobars --no-first-run --start-maximized --kiosk

```


```

sudo nano /var/webapps/kpos/shared/config/database.yml
sudo nano /var/webapps/kpos/shared/config/application.yml
sudo nano /lib/systemd/system/kiosk.service
sudo nano /etc/apache2/sites-enabled/kpos.conf
sudo nano /etc/hosts
sudo nano /etc/postfix/main.cf
sudo hostnamectl set-hostname kpos8
```

delete chromium singleton files
```
rm -rf /home/cashier/snap/chromium/common/chromium/Singleton*
```


/lib/systemd/system/kiosk.service
```                                                                       
[Unit]
Description=Chromium Kiosk
Wants=graphical.target
After=graphical.target

[Service]
Environment=DISPLAY=:0
Type=simple
# ExecStartPre=/opt/kiosk/cleanup_kiosk.sh
ExecStart=/usr/bin/chromium-browser https://kpos2 -noerrdialogs --disable-infobars --no-first-run --start-maximized --kiosk
Restart=always
User=cashier
Group=cashier

[Install]
WantedBy=graphical.target
```