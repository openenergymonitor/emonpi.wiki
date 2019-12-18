# Draft Started by BPO 18/12/19

# Restore EmonCMS Data & Settings From SD Card

There are a number of occasions where the backup via the backup module fails or the SD Card suffers some corruption. In these cases the restore directly from the SD card may be possible. This is best done to a [fresh install](https://github.com/openenergymonitor/emonpi/wiki/Updating-with-new-SD-Card).

This process has not yet been fully released and is only currently available in `master` branch of EmonCMS.

## Restore data via web interface

(todo)

## Restore data via SSH

1. [SSH](https://guide.openenergymonitor.org/technical/credentials/#ssh) into the Pi running the new image
2. Place the old SD card in a SD card reader and plug into any of the USB ports on the Pi running the new image.
3. Navigate to directory `/opt/emoncms/modules/backup`
```
cd /opt/emoncms/modules/backup
```
4. Run the import script:
```
./usb-import.sh
```
5. Logout and log back into your emoncms account with your original credentials.

**Note**: The script assumes that the USB reader and old SD card is mounted on `/dev/sda` which appears to be consistent over 2 different systems and 3 migration tests that I’ve performed so far.

**Next steps**: I’d like to make this script runnable from a button click in the emoncms UI to remove the need to use SSH.

## Repairing the fielsystem on the Old SD Card

1. Insert SD card in SD card reader and plug in to the emonPi/emonbase/raspberrypi running a fresh copy of the emonSD image.
2. Attempt to recover the SD card partitions e.g:
```
sudo fsck.ext4 /dev/sda2 (root OS partition)
sudo fsck.ext2 /dev/sda3 (data partition)
```
3. Once complete, run the importer tool as above.

## Reference

[Backup module usb-import.sh script (beta)](https://community.openenergymonitor.org/t/backup-module-usb-import-sh-script-beta/12234/)
