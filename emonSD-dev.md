Changes in progress for the next image:

### emonSD 01Nov16

*Stick with 4GB min SD card (8GB+ recommended). Expand partition with `sudo emonSDexpand`*

**Linux**
* Update Linux kernal to at least 4.4.26-v7+ and get latest security & raspi firmware fixes (e.g. Dirty Cow) (dist-upgrade) [forum topic](https://community.openenergymonitor.org/t/dirty-cow-vulnerability/2010/2)
* `$ apt-get clean all` (free up unused packages, approx 700Mb)

**Emoncms**
* Latest Emoncms (currently V9.7.7)
 * New graph module
 * Lots of dashboard fixes and improvements

**emonPi**
* Remove personal GitHub credentials 
* Fix Mosquitto MQTT server hanging after V1.4.10 update [forum thread](https://community.openenergymonitor.org/t/mqtt-log-files/1597/6)
* [Add bash prompt RW indicator](https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/12?u=glyn.hudson), add to ` /etc/bash.bashrc` 
* Install [emonUpload](https://github.com/openenergymonitor/emonupload) to enable easier user emonTx, emonTH firmware updates
* Updated [motd](https://github.com/openenergymonitor/emonpi/blob/master/motd)
* [PlatformIO](https://platformio.org) installed for on-device firmware compiling & updating. [See blog post](https://blog.openenergymonitor.org/2016/06/platformio/).

**nodeRED**
* Add weather underground nodeRED node + [flow example](https://github.com/openenergymonitor/oem_node-red)

**OpenHAB**
* Update to Java 8 - fix my.openhab connection issue [forum thread](https://community.openenergymonitor.org/t/openhab-problems-connecting-through-myopenhab-with-java-8/1232)
* [Disable OpenHAB Jetty server request logs](https://github.com/openenergymonitor/oem_openHab/blob/master/Readme.md#disable-request-log)

***

**For the future builds** 
* [Install Home Assistant](https://github.com/openenergymonitor/oem_home-assistant)
* Consider increasing to 8GB default. Increase root partition & expand data to fill the card [forum thread](https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/4)
* [Investigate more efficient ways to clone SD card](https://github.com/billw2/rpi-clone/)
* [OpenHAB 2](https://community.openenergymonitor.org/t/install-openhab2-on-emonsd-emonpi/1741/8)




