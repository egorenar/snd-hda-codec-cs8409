> This is a guide for those who don't often compile but would like to get sound working on their iMac27 5k using this wonderful device configuration application kindly created by @egorenar. --@ekulbyrnes.

## Resolves `Dummy Audio Output` issue with iMac27 5k (a1419/iMac18,3) that plays no sound.

The default audio driver does not support the hardware configuration of the iMac18,3 for linux out of the box. This driver can resolve this issue by completing the following steps to compile and install the driver for your system.

This instruction set assumes that you successfully hear the Apple Chime on startup but no audible output despite the OS displaying active sound output.

## Configuration instructions

### Device Specs confirmed:
The following steps were completed successfully on a iMac18,3 (a1419) with an AMD Radeon RX 480 Graphics card running with a fresh install Debian13 Trixie (Firmware Version 526.0.0.0.0) with GNOME(Wayland) on Kernel Linux 6.12.90+deb13.1-amd64.
Other devices with the same soundcard chipset may have similar results. Other derivative distros may also have success with this.
I have purposefully rebuilt my testing system and implemented the instructions below with no other system changes present to confirm a clean and successful implementation path.

### Actions:

1. Ensure packages are up-to-date, and be sure you have installed `git`, `linux-headers-amd64`, and `make`.

Instructions:

```bash
user@debian:~$ sudo apt update
user@debian:~$ sudo apt install linux-headers-amd64 git make
```

2. Clone the repo to your home directory with `git clone https://github.com/egorenar/snd-hda-codec-cs8409`.

Example output:

```bash
user@debian:~$ git clone https://github.com/egorenar/snd-hda-codec-cs8409
Cloning into 'snd-hda-codec-cs8409'...
remote: Enumerating objects: 75, done.
remote: Counting objects: 100% (25/25), done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 75 (delta 17), reused 14 (delta 14), pack-reused 50 (from 1)
Receiving objects: 100% (75/75), 189.69KiB | 2.16 MiB/s, done.
Resolving deltas: 100% (54/54), done.
user@debian:~$
```

3. Enter the local repo directory with `cd snd-hda-codec-cs8409`.

Example output:

```bash
user@debian:~$ cd snd-hda-codec-cs8409
user@debian:~/snd-hda-codec-cs8409$
```

4. Run `make` to compile the driver.

Example Output:

```bash
user@debian:~/snd-hda-codec-cs8409$ make
make -C /lib/modules/6.12.90+deb13.1-amd64/build CFLAGS_MODULE="-DAPPLE_PINSENSE_FIXUP -DAPPLE_CODECS -DCONFIG_SND_HDA_RECONFIG=1 -Wno-unused-variable -Wno-unused-function" M=/home/user/snd-hda-codec-cs8409 modules
make[1]: Entering directory '/usr/src/linux-headers-6.12.90+deb13.1-amd64'
  CC [M[ /home/user/snd-hda-codec-cs8409/patchcs8409.o
...
... <<various compilation warnings - you can disregard these>>
...
CC [M] /home/user/snd-hda-codec-cs8049/patch_cs8409-tables.o
LD [M] /home/user/snd-hda-codec-cs8049/snd-hda-codec-cs8409.o
MODPOST /home/user/snd-hda-codec-cs8049/Module.symvers
CC [M] /home/user/snd-hda-codec-cs8049/snd-hda-codec-cs8409.mod.o
CC [M] /home/user/snd-hda-codec-cs8049/.module-common.o
LD [M] /home/user/snd-hda-codec-cs8049/snd-hda-codec-cs8409.ko
BTF [M] /home/user/snd-hda-codec-cs8049/snd-hda-codec-cs8409.ko
make[1]: Leaving directory '/usr/src/linux-headers-6.12.90+deb13.1-amd64'
user@debian:~/snd-hda-codec-cs8409$
```

5. Run `make install` to install the compiled application.

Example Output:
```bash
user@debian:~/snd-hda-codec-cs8409$ sudo make install
mkdir -p /lib/modules/6.12.90+deb13.1-amd64/updates
cp snd-hda-codec-cs8409.ko /lib/modules/6.12.90+deb13.1-amd64/updates
depmod -a
user@debian:~/snd-hda-codec-cs8409$
```

6. Reboot machine `sudo reboot` and login.

Instructions:
```bash
user@debian:~/snd-hda-codec-cs8409$ sudo reboot
Rebooting...
```

7. Test audio using your distro's sound test utility, or open something fun.
