The emonSD is a pre-built SD card for Raspberry Pi running as an emonPi / emonBase. 

### Identify Image Version

Image build versions can be identified in two ways: 

#### 1. emonPi LCD

View emonPi LCD at startup or press the LCD button the scroll through the pages until `emonSD-XX` is displayed.

#### 2. /boot partition 

Requires SSH access or put the SD card into another computer. Look for a file called `emonSD-XXX` in the FAT /boot partition:

`$ sudo ls /boot | grep emonSD`

**​All images have: **

*   Read-only root file -system
*   4GB min SD card size, 8GB  recommended *(shop bought emonSD cards are expanded to 8GB)*
*   Latest images have been built using [emonPi SD card build guide](https://github.com/openenergymonitor/emonpi/blob/master/docs/SD-card-build.md)

***

### [a.) Purchase pre-built SD card](https://shop.openenergymonitor.com/pre-loaded-emonsd-microsd-card-for-raspberry-pi/)

or

### b.) Download image & flash to SD card:
* [Raspberry Pi SD card image flash guide](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)
* [Flash using Etcher](https://www.etcher.io/): a powerful OS image flasher built with web technologies to ensure flashing an SDCard or USB drive is pleasant and safe experience. It protects you from accidentally writing to your hard-drives, ensures every byte of data was written correctly and much more. 
* Expand data partition to fill SD card if 8GB or greater card is used: 
 * [Connect via SSH](https://https://guide.openenergymonitor.org/technical/credentials/#ssh) an run `$ sudo emonSDexapnd`

### [User Guide Setup Instructions](http://guide.openenergymonitor.org)

***

### emonSD-03May16- RELEASE

[Download (1.7GB)](http://files.openenergymonitor.org/emonSD-03May16.img.zip) | [UK Mirror 1](http://217.9.195.227/files/emonSD-03May16.img.zip) | [Forum Discussion](https://community.openenergymonitor.org/t/emonsd-03may16-release/145)

```
MD5 Checksum (zip): d102aff6dafd89d2e4d3209eee964251
MD5 Checksum (.img): 08557bda1c12daa76ab94bef0c04f3fd
```

*   Based on RASPBIAN JESSIE LITE (2015-11-21) `SSH user,pass:pi,emonpi2016`
*   Linux Kernal 4.1.19-v7+
*   RasPi Firmware & packages updated to support Raspberry Pi3 & onboard Wifi ([RasPi3 BT disabled](https://blog.openenergymonitor.org/2016/03/raspberry-pi-3/))
*   Tested to work on RasPi 3, 2 Model B+, B, A and even [Pi zero](https://community.openenergymonitor.org/t/emonsd-03may16-release/145/66)!
*   Emoncms V9.5.1 | 2016.04.28 [stable branch](https://github.com/emoncms/emoncms/tree/stable)
*   emonHub [emon-pi variant](https://github.com/openenergymonitor/emonhub) - now default HTTPS to Emoncms.org
*   [MQTT LightWave RF OOK](https://github.com/openenergymonitor/lightwaverf-pi)
*   [NodeRED 13.4 - with custom OEM setup](https://github.com/openenergymonitor/oem_node-red) *port:1880* `user,pass:emonpi,emonpi2016`
*   [OpenHab 1.8.2 - with custom OEM setup](https://github.com/openenergymonitor/oem_openhab) *port:8080* `user,pass:pi,emonpi2016`
*   Mosquitto MQTT server V1.4.8 with authentication *port:1883* `user,pass:emonpi,emonpimqtt2016`
*   MYSQL `username: emoncms, password:emonpiemoncmsmysql2016` port 3306 (not open externally) 
* [GSM 3G USB modem support](https://guide.openenergymonitor.org/setup/connect/#5-connect-via-3g-gsm-optional) 

New Changes 
[forum discussion](https://openenergymonitor.org/emon/node/12566)
* Append `gpu_mem=16` to `/boot/config.txt` to give us more RAM at expense of GPU
* Symlink `fstab` in emonpi repo to `/etc/fstab` to allow updating 
* Reduce garbage in /var/log/messages but to Raspbian bug 
* Fix log rotate to includue all log files to ensure /var/log does not fill up
* RasPi3 SSHD fix
* Fix language pack support (install gettext & locales), language setting in 'Account' now works out the box 
* Fix node-RED flows to survive update cycle 
* Trim SD card (allow 60mB of unallocated partition) to fit on all (or majority) of 4GB SD cards, shop pre-built SD cards included with emonPi / emonBase will be 8GB with ~/data partition expanded accordingly. 
* Generate new SSH keys


***

### March 29th - RC2

[Forum Discussion](https://openenergymonitor.org/emon/node/12437

```
MD5 Checksum (zip): 15e5fef75dd9729c13ef9f9de1a290b2
MD5 Checksum (.img): 78f6caaf926b255438367244f6faa71d
```

*   Based on RASPBIAN JESSIE LITE (2015-11-21) `SSH user,pass:pi,emonpi2016`
*   RasPi Firmware & packages updated to support Raspberry Pi3 & onboard Wifi ([RasPi3 BT disabled](https://blog.openenergymonitor.org/2016/03/raspberry-pi-3/))
*   Emoncms V9.4 [stable branch](https://github.com/emoncms/emoncms/tree/stable)
*   emonHub [emon-pi variant](github.com/openenergymonitor/emonhub) - now default HTTPS to Emoncms.org
*   [MQTT LightWave RF OOK](https://github.com/openenergymonitor/lightwaverf-pi)
*   [NodeRED 13.3 - with custom OEM setup](https://github.com/openenergymonitor/oem_node-red) *port:1880* `user,pass:emonpi,emonpi2016`
*   [OpenHab 1.8.2 - with custom OEM setup](https://github.com/openenergymonitor/oem_openhab) *port:8080* `user,pass:pi,emonpi2016`
*   Mosquitto MQTT server V1.4.8 with authentication *port:1883* `user,pass:emonpi,emonpimqtt2016`
*   Nodes module depreciated in favour of [MQTT_input script](https://github.com/emoncms/emoncms/blob/master/scripts/phpmqtt_input.php) direct to Emoncms Inputs. see [MQTT info](https://github.com/emoncms/blob/master/docs/RaspberryPi/MQTT.md) 
*   [Emoncms Wifi module](http://github.com/emoncms/wifi) - bug fixes: support for open-networks + SSID with spaces 
*   [Support for HiLink GSM 3G USB dongle](http://github.com/openenergymonitor/huawei-hilink-status)
*   [Beta Support for enabling wifiAP](https://github.com/openenergymonitor/emonpi/blob/master/wifiAP/wifiAP.md) `sudo wifiAP start | stop`
*   emonPi LCD now displays signal strength from GSM HiLink dongle if connected 
*   emonPi LCD script overhauled, much snappier page changing, bootup hang issue fixed 
*   emonPi LCD now logs to /var/log/emonpilcd/emonpilcd
*   SD card data partition expansion script included: `sudo emonSDexpand`
*   [Emoncms Graph vis module](https://github.com/emoncms/graph) included and set as default feedviewer
*   service-runner extended to include emonPi update as well as backup import/export. Real-time logviewer and responsive emonPi update starting
*   [Backup & restore module fixes](https://github.com/emoncms/backup) Fix 20Mb import file PHP upload limit removed
* Service-runner method for executing backup imports, exports and update process​

***

### emonSD-20Feb16 - RC1 

[Forum thread](https://openenergymonitor.org/emon/node/12212)

*   Based on RASPBIAN JESSIE LITE (2015-11-21) 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 
*   Nodes module depreciated in favour of [MQTT_input script](https://github.com/emoncms/emoncms/blob/master/scripts/phpmqtt_input.php) direct to Emoncms Inputs. see [MQTT info](https://github.com/emoncms/blob/master/docs/RaspberryPi/MQTT.md) 

*   Includes service-runner method for executing backup imports, exports and update process​
* Nodes module depreciated in favour of [MQTT_input script](https://github.com/emoncms/emoncms/blob/master/scripts/phpmqtt_input.php) direct to Emoncms Inputs. see [MQTT info](https://github.com/emoncms/blob/master/docs/RaspberryPi/MQTT.md) 

***

### emonSD-16Feb16 - Beta2

[Forum Thread](http://openenergymonitor.org/emon/node/12189)

*   **​**Based on RASPBIAN JESSIE LITE (2015-11-21) 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 
* Nodes module depreciated in favour of [MQTT_input script](https://github.com/emoncms/emoncms/blob/master/scripts/phpmqtt_input.php) direct to Emoncms Inputs. see [MQTT info](https://github.com/emoncms/blob/master/docs/RaspberryPi/MQTT.md) 

***

### emonSD-12Feb16 - Alpha1

[Forum Thread](http://openenergymonitor.org/emon/node/12164)

*   Based on RASPBIAN JESSIE LITE (2015-11-21) 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 
* Nodes module depreciated in favour of [MQTT_input script](https://github.com/emoncms/emoncms/blob/master/scripts/phpmqtt_input.php) direct to Emoncms Inputs. see [MQTT info](https://github.com/emoncms/blob/master/docs/RaspberryPi/MQTT.md) 

***

### emonSD-22Dec15 - Beta1

[Forum Thread](http://openenergymonitor.org/emon/node/11799)

*   Based on minibian lightweight Jessie (12-11-15) 
*   Includes node module 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 

***

### emonSD-17Jun15 - STABLE (but outdated) 

[Download](http://files.openenergymonitor.org/emonSD-17Jun2015.img.zip) | [Forum Thread](https://openenergymonitor.org/emon/node/10729)

*   **Shipped on all emonPi's Jun15-March16**
*   Emoncms V8 
*   2015-05-05 version of Raspbian 
*   Mosquitto MQTT with no authentication (port closed) **​**

***

### emonpi-28may2015

*   First emonPi release
*   Emoncms V8
*   Shipped with first batch of Kickstarter backer units 
*   Shipped on emonpi's May15-June15

***

# Development 

Changes in progress for the next image:

### emonSD-Sep16- DEV

**Done**
* Update to Java 8 - fix my.openhab connection issue [forum thread](https://community.openenergymonitor.org/t/openhab-problems-connecting-through-myopenhab-with-java-8/1232)
* Fix Mosquitto MQTT server hanging after V1.4.10 update 
* Latest Emoncms (currently V9.7.7)
 * New graph module
 * Lots of dashboard fixes and improvements
* Remove personal github credentials 
* Add weather underground nodeRED node + flow example

**To do**
* [PlatformIO](https://platformio.org) installed for on-device firmware compiling & updating. [See blog post](https://blog.openenergymonitor.org/2016/06/platformio/). 
 * Investigate minimal install https://community.platformio.org/t/minimal-platformio-cli-install/833/2
* ~~Install Home Assistant: https://github.com/openenergymonitor/oem_home-assistan~~
* Move to 8GB image, Increase root partition & expand data to fill the card [forum thread](https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/4)
* [Disable OpenHAB Jetty server request logs](https://github.com/openenergymonitor/oem_openHab/blob/master/Readme.md#disable-request-log)
* `$ apt-get clean all` [free up unused packages, approx 700Mb](https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/9?u=glyn.hudson)
* [clone SD using](https://github.com/billw2/rpi-clone/)
* Update Linux kernal to at least 4.4.26-v7+ and get latest security & raspi firmware fixes (e.g. Dirty Cow) (run dist-upgrade etc.) [forum topic](https://community.openenergymonitor.org/t/dirty-cow-vulnerability/2010/2)
* Install [emonUpload](https://github.com/openenergymonitor/emonupload) to enable easier user emonTx, emonTH firmware updates
* [Add bash prompt RW indicator]( /etc/bash.bashrc), add to ` /etc/bash.bashrc` :

```
set_bash_prompt(){
    fs_mode=$(mount | sed -n -e "s/^\/dev\/mmcblk0p2 on \/ .*(\(r[w|o]\).*/\1/p")

    if [ $(id -u) -eq 0 ];
      then
        PS1='\[\033[01;31m\]\u@\h${fs_mode:+($fs_mode)}\[\033[00m\]:\[\033[01;34m\]\W\[\033[00m\]\$ '
      else
        PS1='\[\033[01;32m\]\u@\h${fs_mode:+($fs_mode)}\[\033[00m\]:\[\033[01;34m\]\W\[\033[00m\]\$ '
    fi
}

# setup fancy prompt
PROMPT_COMMAND=set_bash_prompt
```

