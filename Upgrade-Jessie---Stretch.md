**Used to build emonSD-13Jun18**

emonSD-13June18 Upgraded to Stretch from base Jessie-lite image emonSD-26Oct17. 

This wiki page documents to upgrade process:  

***

The Raspberry Pi 3 B+ requires Debian Stretch. Jessie can be upgraded to stretch with the following procedure. 

**Note: it's not recommended users follow this process, this has been documented for reference. It's please [latest pre-built emonSD image](https://github.com/openenergymonitor/emonpi/wiki/emonSD-pre-built-SD-card-Download-&-Change-Log)**

**Important:** RasPi3B+ has a higher power requirement. Ensure a good quality PSU (2A seems to work, 2.5A recommended) with a 20 AWG USB power cable. The power LED on the Pi should stay red all the time if the red LED goes out this indicates a low voltage warning. See `dmesg`. We have underclocked the 3B+ back to 1.2Ghz (same as 3B) to reduce the power requirement. See this great article on USB cable voltage drop vs conductor thickness: http://goughlui.com/2014/10/01/usb-cable-resistance-why-your-phonetablet-might-be-charging-slow/

Form thread reference (big thanks to Paul Reed, pb66 and others): 
https://community.openenergymonitor.org/t/raspbian-stretch/5096
https://community.openenergymonitor.org/t/installing-emoncms-on-raspbian-stretch/4893
https://community.openenergymonitor.org/t/mosquitto-issues-and-stretch-dietpi/6164

Stretch uses the Mariadb database instead of MYSQL for two main reasons;
Firstly, Mariadb 3 is now the default Raspberry Pi database, and replaces MYSQL in the Raspbian source list.
Secondly, Mariadb is open-source, which fits nicely into the ethos of emoncms.

Other notable changes are that it uses PHP v7.0, and php-redis v3.1.1. Most other modules/packages have been also updated.

See this excellant overview of the OS level changes from Jessie > Stretch: https://raspberrypi.stackexchange.com/questions/37920/how-do-i-set-up-networking-wifi-static-ip-address/37921#37921

****
## Remove Mosquitto

Since the emonSD currently has the latest version of mosquitto installed from  http://repo.mosquitto.org/debian and this version has [known issues](https://community.openenergymonitor.org/t/mosquitto-issues-and-stretch-dietpi/6164/8) with Stretch. It's best to remove mosquitto and the deb sources prior to the upgrade the install the official Stretch package of Mosquitto after the upgrade.

```
sudo apt-get purge mosquitto
sudo rm /etc/apt/sources.list.d/mosquitto-jessie.list 
```

## Update to Stretch 

From: http://baddotrobot.com/blog/2017/10/26/upgrade-raspian-jessie-to-stretch/

### Prepare 

```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get dist-upgrade
Verify nothing is wrong. Verify no errors are reported after each command. Fix as required (you’re on your own here!).
```

```
$ dpkg -C
$ apt-mark showhold
```

Optionally upgrade the firmware.

`$ sudo rpi-update`
    
### Prepare apt-get

Update the sources to apt-get. This replaces “jessie” with “stretch” in the repository locations giving apt-get access to the new version’s binaries.

```
$ sudo sed -i 's/jessie/stretch/g' /etc/apt/sources.list    
$ sudo sed -i 's/jessie/stretch/g' /etc/apt/sources.list.d/raspi.list    
```

Verify this caught them all. Run the following, expecting no output. If the command returns anything having previously run the sed commands above, it means more files may need tweaking. Run the sed command for each.

`$ grep -lnr jessie /etc/apt`
Speed up subsequent steps by removing the list change package.

`$ sudo apt-get remove apt-listchanges`

### Do the Upgrade

```
$ sudo apt-get update && sudo apt-get upgrade -y
$ sudo apt-get dist-upgrade -y
```

### Cleanup old outdated packages.

`$ sudo apt-get autoremove -y && sudo apt-get autoclean`

Verify with `cat /etc/os-release`.

### Update Firmware

You’ve come this far, might as well get the latest firmware.

`$ sudo rpi-update`    

*** 
## Fix mariadb

`sudo systemctl status mariadb.service`

MariaDB failed to start `Can't create test file /home/pi/data/mysql/emonpi.lower-test`
From: https://stackoverflow.com/questions/38529205/mariadb-cannot-start-after-update-warning-cant-create-test-file-home-mysql

In

`sudo nano  /lib/systemd/system/mariadb.service`  

Change 

`ProtectHome=true` to `ProtectHome=false`

Then reload 

`sudo systemctl daemon-reload`

## Install & Configure Mosquitto

```
sudo apt-get install mosquitto
```
Which currently install V1.4.10 (as of 17th May 18)
Configure mosquitto as before:

```
sudo nano /etc/mosquitto/mosquitto.conf
allow_anonymous false
password_file /etc/mosquitto/passwd
```
## Set WiFi country code

RasPi 3B+ requires country code to be set before wifi will activate. Set GB as default with the option to change at startup. We have added a setup option to emoncms-setup module to set the country. 

```
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf 
country=GB
```
Enable WiFi

`sudo rfkill unblock wifi` 

## Fix apache2 (systemd) on read-only FS

Apache2 won't run when file-system is in RO mode after Strech upgrade. The issue was traced back to https://github.com/systemd/systemd/issues/5610. Thanks to Paul, see [forum thread](https://community.openenergymonitor.org/t/dev-work-in-progress-upgrade-emonsd-to-raspbian-stretch-raspberry-pi-3b/7442) Mounting `/var/tmp` as RW in `tmpfs` fixed the issue. The following entry was added to `/etc/fstab`:

`tmpfs           /var/tmp         tmpfs   nodev,nosuid,size=1M,mode=1777  0  0`

~~`/etc/fstab` is symlinked to `~/emonpi/fstab` and is under version control in the emonpi repo, the above change has been added to fstab the emonpi repo: https://github.com/openenergymonitor/emonpi/commit/f81c282b74bd9e3e99e7426cedff42a8758ba6e4~~

Update: we have added a new dedicated fstab for Stretch which is symlinked

https://github.com/openenergymonitor/emonpi/blob/master/fstab-stretch

## Re-enable Apache modrewrite 

Following: https://github.com/emoncms/emoncms/blob/master/docs/LinuxInstall.md#configure-apache

## Disable Redis persistence 

Comment out save from `/etc/redis/redis.conf`

```
# save 900 1
# save 300 10
# save 60 10000
```

## Switch from php5 to php7

Stretch has deprecated php5 in favor of php7, let's make the switch:

Check php7 dependencies are all installed:

`sudo apt-get install -y apache2 mariadb-server mysql-client php7.0 libapache2-mod-php7.0 php7.0-mysql php7.0-gd php7.0-opcache php7.0-curl php-pear php7.0-dev php7.0-mcrypt php7.0-common redis-server git build-essential`

From the [Emoncms RasPi install guide](https://github.com/emoncms/emoncms/blob/master/docs/RaspberryPi/readme.md#installation)
 
Disable php5 & enable php7

```
sudo a2dismod php5
sudo a2enmod php7.0
sudo systemctl restart apache2
```

Check `phpinfo()` to check we're running php7

Php7 has changed the default `session.save_path` from `tmp` to `/var/lib/php/sessions`. To make this work on our read-only root file system we will mount `/var/lib/php/sessions` as tmpfs. The corresponding energy was added to `/etc/fstab`:

`tmpfs           /var/lib/php/sessions     tmpfs   nodev,nosuid,nofail,size=5M,mode=1777  0  0`

https://github.com/openenergymonitor/emonpi/commit/f658535d011311c69ba8a39c30738c275f8901a1

Now we're up and running php7 we need to make the same changes to `php.ini` for php7 for the backup module to work:

`sudo nano /etc/php/7.0/apache2/php.ini`

See setup section in readme: https://github.com/emoncms/backup

### Mosquitto Client

    sudo pecl install Mosquitto-alpha
    printf "extension=mosquitto.so" | sudo tee /etc/php/7.0/mods-available/mosquitto.ini 1>&2
    sudo phpenmod mosquitto

## Install raspberrypi-sys-mods

Handles setting Wifi country code and alerting user if not set

`sudo apt-get install raspberrypi-sys-mods`

## Disable services 

Disable all the services so they don't start until the tempfs logfile enviroment is created by rc.local. We cna then start the services manually and in the correct order in rc.local

``` 
  sudo systemctl disable mysql 
  sudo systemctl disable redis-server 
  sudo systemctl disable mosquitto 
  sudo systemctl disable emonhub 
  sudo systemctl disable emonPiLCD 
  sudo systemctl disable apache2 
  sudo systemctl disable feedwriter 
  sudo systemctl disable mqtt_input
  sudo systemctl disable lwrfd
```

See rc.local (note the same Jessieminimal rc.local is used for this Stretch image):
https://github.com/openenergymonitor/emonpi/blob/master/rc.local_jessieminimal

## Install latest RasPi 3B+ on-board WiFi drivers 

```
sudo apt remove firmware-brcm80211
sudo apt install firmware-brcm80211
```
Forum thread: https://www.raspberrypi.org/forums/viewtopic.php?t=216616

# Underclock to 1.2Ghz

The RasPi 3B ran at 1.2Ghz, the same chip on the rasPi 3B+ is overclocked by default to 1.4Ghz. It was found the higher clock speed caused Wifi instability due to increased power requirements. Since we don't need the extra speed we can underclock the 3B+ back t0 1.5GHz. This will also reduce the temperature. 

Add to `/boot/config.txt`

``
arm_freq=1200
arm_freq_min=600
``

Check with `lscpu | grep "MHz"`
