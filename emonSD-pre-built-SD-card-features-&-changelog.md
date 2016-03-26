## **emonPi / emonBase Features & change log**

The emonSD is a pre-built SD card for the Raspberry Pi to run as an emonPi / emonBase

Image build versions can be identified by file in /boot partition:

<pre>$ sudo ls /boot | grep emonSD</pre>

**​All images have: **

*   Read-only root file -system
*   4GB min SD card size
*   Latest images have been built using [emonPi SD card build guide](https://github.com/openenergymonitor/emonpi/blob/master/docs/SD-card-build.md)

**March 16 - RC2 (yet to be released!) **

*   Based on RASPBIAN JESSIE LITE (2015-11-21) 
*   Firmware & packages updated to support Raspberry Pi3 & onboard Wifi ([RasPi3 BT disabled](https://openenergymonitor.org/emon/node/12311))
*   Emoncms V9.4 [stable branch](https://github.com/emoncms/emoncms/tree/stable)
*   emonHub [emon-pi variant](github.com/openenergymonitor/emonhub)
*   [MQTT LightWave RF OOK](https://github.com/openenergymonitor/lightwaverf-pi)
*   [NodeRED 13.3 - with custom OEM setup](https://github.com/openenergymonitor/oem_node-red)
*   [OpenHab 1.8.2 - with custom OEM setup](https://github.com/openenergymonitor/oem_openhab)
*   Mosquitto MQTT server V1.4.8 with authentication (port open) 
*   [Emoncms Wifi module](http://github.com/emoncms/wifi) - bug fixes: support for open-networks + SSID with spaces 
*   [Support for HiLink GSM 3G USB dongle](http://github.com/openenergymonitor/huawei-hilink-status)
*   [Beta Support for enabling wifiAP](https://github.com/openenergymonitor/emonpi/blob/master/wifiAP/wifiAP.md) `sudo wifiAP start | stop'
*   emonPi LCD now displays signal strength from GSM HiLink dongle if connected 
*   emonPi LCD script overhauled, much snappier page changing, bootup hang issue fixed 
*   emonPi LCD now logs to /var/log/emonpilcd/emonpilcd
*   SD card data partition expansion script included: `sudo emonSDexpand`
*   [Emoncms Graph vis module](https://github.com/emoncms/graph) included and set as default feedviewer
*   service-runner extended to include emonPi update as well as backup import/export. Real-time logviewer and responsive emonPi update starting
*   [Backup & restore module fixes](https://github.com/emoncms/backup) Fix 20Mb import file PHP upload limit removed

**[emonSD-20Feb16 - RC1 ](https://openenergymonitor.org/emon/node/12212)**

*   Based on RASPBIAN JESSIE LITE (2015-11-21) 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 
*   Includes service-runner method for executing backup imports, exports and update process​

**[emonSD-16Feb16 - Beta2](http://openenergymonitor.org/emon/node/12189)**

*   **​**Based on RASPBIAN JESSIE LITE (2015-11-21) 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 

**[emonSD-12Feb16 - Alpha1](http://openenergymonitor.org/emon/node/12164)**​

*   Based on RASPBIAN JESSIE LITE (2015-11-21) 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 

**[emonSD-22Dec15 - Beta1](http://openenergymonitor.org/emon/node/11799)**

*   Based on minibian lightweight Jessie (12-11-15) 
*   Includes node module 
*   LightWave RF OOK
*   NodeRED 
*   OpenHab
*   ​Mosquitto MQTT with authentication (port open) 

**[emonSD-17Jun15](https://openenergymonitor.org/emon/node/10729)**

*   Shipped on all emonPi's Jun15-March16
*   Emoncms V8 
*   2015-05-05 version of Raspbian 
*   Mosquitto MQTT with no authentication (port closed) **​**

**emonpi-28may2015**

*   First emonPi release
*   Emoncms V8
*   Shipped with first batch of Kickstarter backer units 
*   Shipped on emonpi's May15-June15