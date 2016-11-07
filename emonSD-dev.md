Changes in progress for the next image:

### emonSD-07Nov16 BETA

[Download (1.5GB)]http://files.openenergymonitor.org/emonSD-07Nov16.img.zip)

```
(.img) MD5: 0abe03fee9783b4bab359aa39419ce08
(.zip) MD5: e26c0ad7a9eb69d25a9e759856649c02 
```

*Stick with 4GB min SD card (8GB+ recommended). Expand partition with `sudo emonSDexpand`*

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       3.4G  2.1G  1.2G  64% /
devtmpfs        483M     0  483M   0% /dev
tmpfs           487M     0  487M   0% /dev/shm
tmpfs           487M  6.6M  480M   2% /run
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           487M     0  487M   0% /sys/fs/cgroup
tmpfs            40M  3.8M   37M  10% /var/lib/openhab
tmpfs           1.0M  4.0K 1020K   1% /var/lib/dhcpcd5
tmpfs           1.0M     0  1.0M   0% /var/lib/dhcp
tmpfs            50M  328K   50M   1% /var/log
tmpfs            30M   52K   30M   1% /tmp
/dev/mmcblk0p1   60M   21M   40M  35% /boot
/dev/mmcblk0p3  194M   37M  147M  21% /home/pi/data
```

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
* [Disable OpenHAB Jetty server request logs](https://github.com/openenergymonitor/oem_openHab/blob/master/Readme.md#disable-request-log). Stop filling up /var/log partition.

**Emoncms Server Info**

```
Server Information
Emoncms	Version	low-write 9.7.7 | 2016.10.29
Modules	app, config, dashboard, graph, wifi
Buffer	0 feed points pending write
Writer	Daemon is running with sleep 60s
Server	OS	Linux 4.4.26-v7+
Host	emonpi emonpi (127.0.1.1)
Date	2016-11-01 00:52:38 UTC
Uptime	00:52:38 up 5 min, 1 user, load average: 0.76, 0.65, 0.31
HTTP	Server	Apache/2.4.10 (Raspbian) HTTP/1.1 CGI/1.1 80
Database	Version	MySQL 5.5.52-0+deb8u1
Host	localhost (127.0.0.1)
Date	2016-11-01 00:52:38 (UTC 00:00‌​)
Stats	Uptime: 5583 Threads: 3 Questions: 1699 Slow queries: 0 Opens: 61 Flush tables: 1 Open tables: 50 Queries per second avg: 0.304
Redis	Version	2.8.17
Host	localhost:6379 (127.0.0.1)
Size	0 keys (471.91K)Flush
Uptime	0 days
MQTT	Version	1.4.10
Host	localhost:1883 (127.0.0.1)
Pi	CPU Temp	41.86°CShutdownReboot
Release	emonSD-01Nov16
Memory	RAM	
Used 25.23%
Total: 973.11 MB Used: 245.53 MB Free: 727.58 MB
Disk	Mount	Stats
/	
Used 60.45%
Total: 3.33 GB Used: 2.01 GB Free: 1.16 GB
/boot	
Used 34.67%
Total: 59.95 MB Used: 20.78 MB Free: 39.16 MB
/home/pi/data	
Used 19.04%
Total: 193.66 MB Used: 36.87 MB Free: 146.8 MB
PHP	Version	5.6.27-0+deb8u1 (Zend Version 2.6.0)
Modules	Core   date   ereg   libxml   openssl   pcre   zlib   bcmath   bz2   calendar   ctype   dba   dom   hash   fileinfo   filter   ftp   gettext   SPL   iconv   mbstring   session   posix   Reflection   standard   shmop   SimpleXML   soap   sockets   Phar   exif   sysvmsg   sysvsem   sysvshm   tokenizer   wddx   xml   xmlreader   xmlwriter   zip   apache2handler   PDO   curl   dio   json   mcrypt   mosquitto   mysql   mysqli   pdo_mysql   readline   redis   mhash   Zend OPcache  
```

By default emonSD has a number of services running, if you don't want to use these they can be disabled with:

```
pi@emonpi:~ $ sudo systemctl disable openhab.service  
pi@emonpi:~ $ sudo systemctl disable nodered.service  
pi@emonpi:~ $ sudo systemctl disable emonPiLCD.service  
pi@emonpi:~ $ sudo systemctl disable apache2.service  
```

***

**For the future builds** 
* [Install Home Assistant](https://github.com/openenergymonitor/oem_home-assistant)
* Consider increasing to 8GB default. Increase root partition & expand data to fill the card [forum thread](https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/4)
* [OpenHAB 2](https://community.openenergymonitor.org/t/install-openhab2-on-emonsd-emonpi/1741/8)

***

## Image generation process 

[Info source](https://evilshit.wordpress.com/2014/02/07/how-to-trim-disk-images-to-partition-size/)

Image SD-card using dd to only image the partitioned part of the disk:

`$ fdisk -l /dev/sdc`

and then use dd with the units size and largest end block number + 1 to copy all partitions from the SD card to an image file. With the data from the example above you would enter

`$ dd if=/dev/sdc bs=512 count=3667968 of=myimage.img`

or if image is already created trim to partitioned size without any wasted space. 

`$ fdisk -l myimage.img`

The output should look something like this:

```
Disk myimage.img: 7969 MB, 7969177600 bytes, 15564800 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x417ee54b

      Device Boot      Start         End      Blocks   Id  System
myimage.img1            2048      186367       92160    c  W95 FAT32 (LBA)
myimage.img2          186368     3667967     1740800    5  Extended
myimage.img5          188416     3667967     1739776   83  Linux
The information you need is the unit size (512 bytes) and the largest end block number (3667967). Since block counting starts at 0, you need to add 1 to the number of blocks. Now you can use truncate to trim the image to the size of the actually used space.
```

`$ truncate --size=$[(3667967+1)*512] myimage.img`

* [Investigate more efficient ways to clone SD card](https://github.com/billw2/rpi-clone/)

***

# New Image Checklist

- First bootupdate (~/data/emonpiupdatel.log) should not exist until first boot
- Log rotate 
- Check logfiles
- Check services 


