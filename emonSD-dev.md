
## For the future builds

* [Consider Home Assistant?](https://github.com/openenergymonitor/oem_home-assistant)
* Consider increasing to 8GB default. Increase root partition & expand data to fill the card [forum thread](https://community.openenergymonitor.org/t/increase-emonsd-pre-built-sd-card-to-8gb-min/1730/4)
* [Consider OpenHAB 2?](https://community.openenergymonitor.org/t/install-openhab2-on-emonsd-emonpi/1741/8)
* [Raspberry Pi watchdog](http://www.switchdoc.com/2014/11/reliable-projects-using-internal-watchdog-timer-raspberry-pi/)
* [php-redis 3.11 update?](https://community.openenergymonitor.org/t/php-redis-version/3124/11) - WAIT until ARM issue with redis is fixed [github issue](https://github.com/emoncms/emoncms/issues/660) | [phpredis issue](https://github.com/phpredis/phpredis/issues/1156)

### TODO: emonSD-13Jun18

- Fix setting clock frequency on older Pi boards. Need to autodetect :https://community.openenergymonitor.org/t/beta-test-emonsd-13jun18-image-on-raspberry-pi-2b/7923
- Fix WiFi AP mode setup 

### DONE : emonSD Oct 2017

* Consider using `dtoverlay=pi3-miniuart-bt` instead of `dtoverlay=pi3-disable-bt` in `/boot/config.txt`
This will allow us to not disable the BT function. - DONE
* [NTP time update](https://community.openenergymonitor.org/t/emontx-communication-with-rpi/3659/2). [DONE](https://github.com/openenergymonitor/emonpi/commit/0081b6d4724cb2a1445adc22eef777fd1aa3797c)
* [Random seed](https://community.openenergymonitor.org/t/random-seed/3637) and [this](https://community.openenergymonitor.org/t/random-seed/3637/9?u=glyn.hudson)
* Install `npm install node-red-contrib-emonpixel` -DONE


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

## Update Scripts Allow list 

Add emonSD-XXX name to 'allowed list' in the following scripts:

- `service-runner-update.sh`
- `emoncmsupdate.sh`


