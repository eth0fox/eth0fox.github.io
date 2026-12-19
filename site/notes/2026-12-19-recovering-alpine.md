---
layout: post
category: scraps
tags:
  - notes
  - linux
  - alpine
  - apk
title: Recovering broken Alpine installation
---
I have a Dell Wyse 3040 thin client that I had running Alpine for a long while, and I decided to plug it back in and run an upgrade. The problem was, the Dell Wyse 3040 is a weird machine, in that, it's an x86 Atom x5 machine that runs off a 5v power supply. It uses a barrel jack for a power supply I don't have, so, yknow, what does a nerd do with something that needs 5v power? Replace it with USB of course! The issue is - even though I have a few power supplies that claim to be able to output the 5V3A this wants, it seems to not like many of them. Maybe it's those transients thingies (idk I'm not an EE) because adding some spare capacitors to the power supply seems to make it happy enough to boot. 

But, not happy enough to `apk upgrade`, and the thing shut off in the middle.  Rebooting the thing, and it 'booted', but while OpenRC was able to start & get me a login prompt, basically nothing else survived, spitting out errors about being unable to load linked libraries. Including apk, and any hope of me fixing this mess from within the OS.
## Actually Fixing It
So, I booted into a live Alpine image from a USB, and set out to fix it.

In the following, `/dev/mmcblk0p3` is the main ext4 partition. On your machine it's most likely something different (like `/dev/nvme0n1p3` or `/dev/sda3`). `apk add lsblk` & then run `lsblk` if you're not sure.

First, you might want to do a fsck on your partition just for good measure. Mine was apparently 'healthy' so this did nothing.
```sh
# ext4, for other file systems this will be different
apk add cmd:fsck.ext4
fsck.ext4 -f /dev/mmcblk0p3
```

Then, you'll need to mount your patient, with a
```sh
mount /dev/mmcblk0p3 /mnt
```

At this point, it'd probably a good idea, if you have anything you'd like to keep, to **back it up.** Just in case.
There are many ways to do this, but the way I do this is:
- on my laptop I run `nc -l 1337 | pv > backup.tar.gz`
- on the machine I want to back up, `cd /mnt`, and then `tar cv etc/foo etc/bar root/important | gzip | nc 192.168.3.2 1337` 
	- to backup the files & folders at `/etc/foo`, `/etc/bar` and `/root/important` 
	- and send it to the machine with IP `192.168.3.2`


From there, we're going to call `apk` with `-p /mnt/` (to tell it to work on the patient, not the live system), and `--repositories-file /mnt/etc/apk/repositories` (to tell it to use the repositories from the patient system, instead what for a live USB will likely just be the packages seeded as part of the Alpine ISO image)

apk's `fix` command doesn't seem to automatically download packages if they're not pre-cached, so run to fetch all the packages we have installed.
```sh
apk -p /mnt/ --repositories-file /mnt/etc/apk/repositories fetch -o /var/cache/apk --world
# 'fetch' APK files for all packages installed (--world), '-o'utput to '/var/cache/apk' 
```

And then, actually get APK to reinstall the system, with
```sh
apk -p /mnt --repositories-file /mnt/etc/apk/repositories fix -r '*'
# 'fix' by '-r'einstalling all ('*') packages 
```