Changes in progress for the next image:

### emonSD DEV

**Done**


**Linux**
* Update Linux kernal to at least 4.4.26-v7+ and get latest security & raspi firmware fixes (e.g. Dirty Cow) (dist-upgrade) [forum topic](https://community.openenergymonitor.org/t/dirty-cow-vulnerability/2010/2)
* `$ apt-get clean all` (free up unused packages, approx 700Mb)

**Emoncms**
* Latest Emoncms (currently V9.7.7)
 * New graph module
 * Lots of dashboard fixes and improvements

**emonPi 
* Remove personal GitHub credentials 
* Fix Mosquitto MQTT server hanging after V1.4.10 update [forum thread](https://community.openenergymonitor.org/t/mqtt-log-files/1597/6)

**nodeRED**
* Add weather underground nodeRED node + [flow example](https://github.com/openenergymonitor/oem_node-red)

**OpenHAB**
* Update to Java 8 - fix my.openhab connection issue [forum thread](https://community.openenergymonitor.org/t/openhab-problems-connecting-through-myopenhab-with-java-8/1232)
* [Disable OpenHAB Jetty server request logs](https://github.com/openenergymonitor/oem_openHab/blob/master/Readme.md#disable-request-log)


**To do**
* [PlatformIO](https://platformio.org) installed for on-device firmware compiling & updating. [See blog post](https://blog.openenergymonitor.org/2016/06/platformio/). 
 * Investigate minimal install https://community.platformio.org/t/minimal-platformio-cli-install/833/2
* ~~Install Home Assistant: https://github.com/openenergymonitor/oem_home-assistan~~ - Decided to wait until HA is more mature
* ~~Move to 8GB image, Increase root partition & expand data to fill the card [forum thread]~~(https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/4). Decided to stick with 4GB for now. 
(https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/9?u=glyn.hudson)
* [clone SD using](https://github.com/billw2/rpi-clone/)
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
