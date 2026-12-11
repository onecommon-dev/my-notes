[Back](../README.md)

# Artix Linux

Contains all of my knowledge of using Artix.

## Things to note when installing

Pick btrfs for root (a.k.a. the boot disk). It will give us snapshots and rollback functionality, extremely important. The Artix installer is smart enough to set up correct volumes for btrfs to work properly, so it is as straight forward as it can get.

## OpenRC

Since we're not on `systemd`, we'll need to configure some of the services ourselves. Generally, this involves creating a file in `/etc/init.d/`, such as `/etc/init.d/grub-btrfsd`, giving it something like
```
#!/sbin/openrc-run
# Copyright 2021 Pascal Jaeger
# Distributed under the terms of the GNU General Public License v3

name="grub-btrfs daemon"
command="/usr/bin/grub-btrfsd"
command_args="$optional_args ${snapshots}"
pidfile="/run/{RC_SVCNAME}.pid"
command_background=true

depend() {
   use localmount
}
```

Making it start at boot, then manually start it now
```
sudo chmod +x /etc/init.d/grub-btrfsd
sudo rc-update add grub-btrfsd default
sudo rc-service grub-btrfsd start
```

## Post-Install initial set-up

[This is a good article](https://www.linux.org/threads/things-to-do-after-installing-artix-linux.39252/) that talks about things to do post-install, but we don't need to read the whole thing, just these parts:

### Updating Artix Linux

System and packages update
```
sudo pacman -Syu
```
Reboot if needed to make sure we're not broken already.

To automate this process, we can use [topgrade](https://github.com/topgrade-rs/topgrade), which is a convenient program that automates all sorts of package manager updating processes. For Arch/Artix, we can install it with
```
yay -S topgrade-bin
```
Then to update our system as well as flatpaks, we can simply run
```
topgrade -c
```
The `-c` is to tell `topgrade` to clean up afterwards.

Of course, we should remember to create a btrfs snapshot before starting the update. To automate that, we can create a script like so
```
sudo timeshift --create --comments "Pre-update backup" --scripted
topgrade -c
sudo fstrim -av
```
I have my weekly `fstrim` done here so that I don't need to setup a scheduler.

Alternatively, we can create a script that will automatically create a timeshift snapshot, update all pacman and AUR packages as well as flatpaks too, without using `topgrade`, we will just have to manually specify the commands. 
```
sudo timeshift --create --comments "Pre-update backup" --scripted   
yay
yay -Yc
yay -Scc
sudo flatpak update
```
Obviously this will require `timeshift`, `yay` and `flatpak` to already be installed.

### Installing needed packages for getting your OS up and running

Install base-devel (a group of packages needed in Arch Linux) and git (needed to clone packages from https://aur.archlinux.org/)
```
sudo pacman -S base-devel git
```

Enable Arch Linux repositories

Resource:
https://wiki.artixlinux.org/Main/Repositories

Install artix-archlinux-support
```
sudo pacman -S artix-archlinux-support
```

Edit /etc/pacman.conf
```
sudo nano /etc/pacman.conf
```

Edit the file placing the following after [galaxy] and it's repositorie:
```
[extra]
Include = /etc/pacman.d/mirrorlist-arch
```

Upgrade packages
```
sudo pacman -Syu 
```

At this point, assuming that everything went smoothly, we should be good to start setting Artix up to our needs. If anything broke at this point, continuing might not be the best idea, and perhaps we need to switch to another distro.

## Setting up

### yay

I'm not sure if `yay` is in Artix's official pacman repos or not, but since we installed `base-devel` and `git`, we can always install `yay` this way:
```
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

### Btrfs

Install `timeshift` and [grub-btrfs](https://github.com/Antynea/grub-btrfs)
```
sudo pacman -S timeshift
```
then
```
sudo pacman -S grub-btrfs
```

It might be safer to install them one at a time. `timeshift` will give us a GUI to create and delete snapshots, while `grub-btrfs` will create grub boot entries so we can boot directly into these snapshots.

Note that Artix uses OpenRC, so `timeshift`'s scheduled snapshots might not work, but we don't need it anyway.

We need to setup `grub-btrfsd` with OpenRC which is a daemon that helps `grub-btrfs` auto-detect `timeshift`'s snapshots as they are created/deleted.

Just need to create this file `/etc/init.d/grub-btrfsd`
```
sudo nano /etc/init.d/grub-btrfsd
```
And put this in the file
```
#!/sbin/openrc-run
# Copyright 2021 Pascal Jaeger
# Distributed under the terms of the GNU General Public License v3

name="grub-btrfs daemon"
command="/usr/bin/grub-btrfsd"
command_args="$optional_args ${snapshots}"
pidfile="/run/{RC_SVCNAME}.pid"
command_background=true

depend() {
   use localmount
}
```
Make the service runs on boot, then optionally start it immediately if we don't want to wait for a reboot
```
sudo chmod +x /etc/init.d/grub-btrfsd
sudo rc-update add grub-btrfsd default
sudo rc-service grub-btrfsd start
```
We should run the below commands manually once initially to setup `grub` with any snapshots that we created with `timeshift` prior to installing `grub-btrfs`
```
sudo /etc/grub.d/41_snapshots-btrfs
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### Installing ufw

Artix does not come with a firewall by default, so we should add one for minimum security. The easiest one seems to be `ufw`.
```
sudo pacman -S ufw ufw-openrc
sudo rc-update add ufw
sudo ufw enable
sudo ufw status
```
You may need to reboot before the `sudo ufw enable` command will work.


### Installing Steam

Since Steam still depends on `multilib` for 32 bit games at the point of writing this article, we'll need to enable it in our sources. [This Arch wiki article](https://wiki.archlinux.org/title/Steam) talks about it. Once this dependency is removed from Steam, we can remove `multilib`.

In `/etc/pacman.conf`, uncomment or add
```
[multilib]
Include = /etc/pacman.d/mirrorlist
```

Then install `steam`
```
sudo pacman -S steam
```

### Installing input-remapper

I use [input-remapper](https://github.com/sezanzeb/input-remapper) to perform simple macros with mouse and keyboard. It can be installed using `yay`
```
sudo yay -S input-remapper-git
```

It comes with a `systemd` service to auto-start the macros at boot, and it obviously won't work with OpenRC. Without the daemon, the `input-remapper-control` terminal command will not work. 

So to make it work in OpenRC
```
sudo nano /etc/init.d/input-remapper-openrc
```
```
#!/sbin/openrc-run
# Copyright 1999-2020 Gentoo Authors
# Distributed under the terms of the GNU General Public License v2

description="Daemon for input-remapper-service"
start() {
    ebegin "input-remapper service"
    start-stop-daemon --background --start --exec /usr/bin/input-remapper-service \
    --make-pidfile --pidfile /run/input-remapper-service.pid
    eend $?
}
#notice the bash like escape to use newlines
depend() {
	need dbus
}
```
```
sudo chmod +x /etc/init.d/input-remapper-openrc
sudo rc-update add input-remapper-openrc default
sudo rc-service input-remapper-openrc start
```

With this service running, we can do something cool like auto-starting and stopping an input remapper profile upon starting a game with a script embedded in a .desktop shortcut, like so
```
#!/usr/bin/env xdg-open

[Desktop Entry]
Type=Application
Name=My Example Game
Icon=path/to/icon
Exec=bash -c 'sudo input-remapper-control --command start --device "Keychron Keychron K1" --preset "MyPreset"; env LUTRIS_SKIP_INIT=1 lutris lutris:rungameid/1; sudo input-remapper-control --command stop --device "Keychron Keychron K1";
Terminal=true
Categories=Game
TryExec=lutris
```

### Installing LACT

I use [LACT](https://github.com/ilya-zlobintsev/LACT) to set power limit for my AMD Instinct MI50. It can be installed with
```
sudo pacman -S lact
```

It comes with a `systemd` service, which is required for it to work properly. We'll need to create an OpenRC service for it manually.
```
sudo nano /etc/init.d/lact-daemon-openrc 
```
```
#!/sbin/openrc-run

# This service allows running LACT with Artix Linux OpenRC.
# Place it under /etc/init.d and make it executable.
# Run
# # rc-update add lact-daemon-openrc 
# # rc-service lact-daemon-openrc start

supervisor=supervise-daemon
command="lact"
command_args="daemon"

depend() {
    need localmount

    after bootmisc consolefont modules netmount
    after ypbind autofs openvpn gpm lircmd
    after quota keymaps
    before alsasound
    want logind

    provide lactd lact-daemon
}
```

Then make it start on boot and manually start it
```
sudo rc-update add lact-daemon-openrc default
sudo rc-service lact-daemon-openrc start
```

Note that there is also a flatpak for LACT, which won't work properly with this, since the service expects `lact` to be in the path. It might work if you modify the command in the service file to start the flatpak version, but I haven't tried.

### Installing flatpak

I like to use flatpaks for things that can be flatpaks, such as my browser. This way, my system is as stable as possible.
```
sudo pacman -S flatpak
```

Then install [Warehouse](https://flathub.org/en/apps/io.github.flattool.Warehouse) to manage flatpaks with a GUI. [Bazaar](https://flathub.org/en/apps/io.github.kolunmi.Bazaar) has better UX, but at this point [it requires systemd](https://github.com/bazaar-org/bazaar/issues/1298).
```
flatpak install flathub io.github.flattool.Warehouse -y
```

Here are some other flatpaks that I use:
```
flatpak install flathub com.brave.Browser -y
flatpak install flathub net.lutris.Lutris -y
flatpak install flathub chat.delta.desktop -y
flatpak install flathub com.github.tchx84.Flatseal -y
flatpak install flathub it.mijorus.gearlever -y
flatpak install flathub com.heroicgameslauncher.hgl -y
flatpak install flathub com.vysp3r.ProtonPlus -y
flatpak install flathub com.github.Matoking.protontricks -y
flatpak install flathub org.qbittorrent.qBittorrent -y
flatpak install flathub org.gnome.gitlab.YaLTeR.VideoTrimmer -y
```

### Installing Vistathemeplasma

Note: This works as of KDE Plasma 6.6.4

I love Vista, and this one is a godsent. 

This theme needs to be cloned from git and compiled. First, follow the tutorial on [the repo itself](https://gitgud.io/aeroshell/vtp/vistathemeplasma/-/blob/Plasma/6.6/INSTALL.md?ref_type=heads), to install all the packages you need for compiling the theme.

Once ready, clone the repo and run the install.sh script with sudo.
```
git clone https://gitgud.io/aeroshell/vtp/vistathemeplasma.git
cd vistathemeplasma
chmod +x install.sh
sudo ./install.sh
```
or use https://gitgud.io/aeroshell/atp/aerothemeplasma.git for Windows 7 theme.
```
git clone https://gitgud.io/aeroshell/atp/aerothemeplasma.git
cd vistathemeplasma
chmod +x install.sh
sudo ./install.sh
```

After installing, reboot, then at the sddm login, select the VistaThemePlasma (Wayland) or (X11) session. (Mostly) everything will be auto-configured.

We still need to download Segoe UI and TerminalVector fonts.
Grab segoeui.tff from [here](https://github.com/mrbvrz/segoe-ui-linux/blob/master/font/segoeui.ttf) and optionally TerminalVector from [here](https://www.yohng.com/software/terminalvector.html). The TerminalVector font is to make the terminal look like Windows command prompt. It does complete the look, but with reduced readability.

Put them both in `~/.local/share/fonts`, then refresh the font cache
```
sudo fc-cache -f -v
```

Now the fonts should be added. Open Fonts settings in KDE and select Segoe UI for everything. Use size 8 for "Small", and size 9 for everything else. Leave the monospace one alone.
```
General - size 9
Small - size 8
Toolbar - size 9
Menu - size 9
Window Title - size 9
```
Leave Anti aliasing enabled, set sub-pixel rendering to RGB and Hinting to Slight.

For the TerminalVector font, open a Konsole window, right click, create new profile, change the font and colour scheme from there.

[A Youtube video](https://www.youtube.com/watch?v=S6l1peUm_c0) recommends adding an environment variable to make the font rendering a bit closer to Vista:

```
sudo nano /etc/environment
```
Add at the end
```
# For vista theme
QML_DISABLE_DISTANCEFIELD=1
```
I'm not sure if this does anything, but it doesn't hurt to have it there.

Finally, we need to install gadgets
```
git clone https://gitgud.io/catpswin56/win-gadgets.git
cd win-gadgets
chmod +x install.sh
sudo ./install.sh
```

After installing gadgets, we should be able to add them to the desktop using KDE's Add or Manage Widgets menu (by right-clicking the taskbar)

## Setting up QEMU/libvirt and PCI passthrough

### Installing QEMU/libvirt

First install the required packages
```
sudo pacman -S \
    qemu-full \
    virt-manager \
	virt-viewer \
    libvirt-openrc \
    ovmf \
    dnsmasq
```
Add my user to the required groups
```
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
```
Edit
```
sudo nano /etc/libvirt/libvirtd.conf
```
Uncomment
```
unix_sock_group = "libvirt"
unix_sock_rw_perms = "0770"
```
Then
```
sudo nano /etc/libvirt/qemu.conf
```
Set
```
user = "yourusername"
group = "libvirt"
```
Set `libvirtd` to start
```
sudo rc-update add libvirtd default
sudo rc-service libvirtd start
```
Add IOMMU to grub
```
sudo nano /etc/default/grub
```
And set the command arguments line for Intel
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt"
```
Or for AMD
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt"
```
Regenerate grub
```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
Add vfio modules
```
sudo nano /etc/mkinitcpio.conf
```
```
MODULES=(vfio_pci vfio vfio_iommu_type1)
```
Regenerate initramfs
```
sudo mkinitcpio -P
```
Reboot

### PCI passthrough

Identify devices
```
lspci -nn
```
Look at the list and find the devices you want to isolate. For example
```
0c:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Turks XT [Radeon HD 6670/7670] [1002:6758]
0c:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Turks HDMI Audio [Radeon HD 6500/6600 / 6700M Series] [1002:aa90]
```
Add these ids to `/etc/modprobe.d/vfio.conf`
```
sudo nano /etc/modprobe.d/vfio.conf
```
```                                                                     
options vfio-pci ids=1002:6758,1002:aa90

# ATI Radeon HD 6670/7670 - 1002:6758,1002:aa90
```
Regenerate initramfs
```
sudo mkinitcpio -P
```
Reboot and verify that the device is now loaded with vfio
```
lscpi -nnk
```

## Tips, tricks and fixing common issues

### Turn on power profile support for laptops

Artix comes with `power-profiles-daemon` and `power-profiles-daemon-openrc` packages installed by default, but the daemon itself isn't run by default. So on laptops, do this to enable the service:
```
sudo rc-update add power-profiles-daemon
sudo rc-service power-profiles-daemon start
```
After turning this on, for my Thinkpad L14 gen 6, I was able to change the power profile to one of Power Saving, Balanced and Performance.

### Wrong fs type, bad option, bad superblock

Occasionally, Dolphin might show this error when trying to mount a media device. Most of the time, this is caused by a dirty flag being unset when the machine was forced shutdown. It happened to me after I needed to force shutdown due to an issue with my GPU (not an issue with Artix itself).

To fix, first identify the device's name with `lsblk`. Or use Dolphin as it tells you the device name when hovering the mouse over the drive's icon.

Then, if the drive is NTFS, run this command to unset the dirty flag
```
ntfsfix -d /dev/sdb2
```
For exfat, run this command to scan for errors and unset the dirty flag
```
sudo fsck.exfat /dev/sdd1
```

### Configure mpv

Artix comes with `mpv` as the video player by default. However, the player closes immediately as playback reaches the end of the file. To make it loop instead of closing, we create a config file like so
```
nano ~/.config/mpv/mpv.conf
```
```
loop-file=inf
```

To add a keyboard shortcut to rotate the video, we create another config file
```
nano ~/.config/mpv/input.conf
```
```
r cycle_values video-rotate "90" "180" "270" "0"
```
This would make the `r` key rotate the video 90 degrees at a time.

### Screenshots

By default Artix doesn't come with any screenshot tools. Since we use KDE, we can use KDE's tool called `spectacle`
```
sudo pacman -S spectacle
```
Admittedly this comes with a bunch of other dependencies, but it should be all part of the KDE ecosystem, so I think it will be fine. `spectacle` itself is pretty awesome.

### Reduce SSD wear

By default, Artix doesn't come with any logging service enabled, so as long as we don't enable one, there shouldn't be any logs written to disk. There are a few things we can do to further reduce SSD wear.

Edit `/etc/fstab` to change the `/var/log` mount to tmpfs, since other applications might still log there. Comment out the existing line that mounts `/var/log`, then add
```
tmpfs                                     /var/log       tmpfs   defaults,noatime,mode=0755,size=200M 0 0
```
While we're in `/etc/fstab`, might as well modify the existing entries to add the below to reduce SSD writes as well
```
noatime,space_cache=v2,commit=120
```
For example:
```
UUID=b2afd5ad-6c6f-40a2-a489-909e4019c017 /              btrfs   subvol=/@,defaults,noatime,compress=zstd:1,space_cache=v2,commit=120 0 0
UUID=b2afd5ad-6c6f-40a2-a489-909e4019c017 /home          btrfs   subvol=/@home,defaults,noatime,compress=zstd:1,space_cache=v2,commit=120 0 0
UUID=b2afd5ad-6c6f-40a2-a489-909e4019c017 /var/cache     btrfs   subvol=/@cache,defaults,noatime,compress=zstd:1,space_cache=v2,commit=120 0 0
```
Note that `space_cache=v2` only applies to btrfs. If you are using ext4, don't add it.

Clean the current logs
```
sudo rm -rf /var/log/*
```
Then force unmount and remount it
```
sudo umount -l /var/log
sudo mount /var/log
```

We should run `fstrim` once a week to trim the SSD, since that is the Linux community's preferred method of SSD trimming. We have the option to use `discard`, which continuously trims the SSD as data is written/deleted, but that depends on how `discard` is implemented by the SSD manufacturer. There were many cases when the SSD itself didn't perform this command well, resulting in much reduced performance. Meanwhile, running `fstrim` once a week provides the same benefits with almost no performance hit.

Artix + OpenRC doesn't enable the `fstrim.timer` by default since it is a systemD integration. We could use `cronie` or `dcron`, but I prefer a simpler solution. Since I always update my system once a week on Saturdays, might as well add this command to that update script.
```
sudo timeshift --create --comments "Pre-update backup" --scripted
topgrade -c
sudo fstrim -av
```

The browser is usually doing a lot of disk writes to its cache, so we can stick the cache to `/tmp`, which is mounted as tmpfs on Artix by default. I use Brave, so I just need to edit its shortcut to append this just before the `%U`, like so
```
--disk-cache-dir=/tmp/brave-cache --disk-cache-size=104857600 %U
```
This will set the cache to RAM and with a size limit of 100MB. If you have way too much RAM like I have, you can increase the size to 200MB by setting it to `209715200` or more.

*Update*:
Turns out this isn't enough, because Chromium browsers write to disk constantly outside of the cache. There is a project called `profile-sync-daemon` that automates moving the whole browser profile to a ramdisk and syncs it back to disk. Out of the box, it doesn't support Brave as well as OpenRC, so we'll need to do some manual work.

Install `profile-sync-daemon`:
```
sudo pacman -S profile-sync-daemon
```
Run it once to generate the initial config file
```
psd
```
Add Brave browser configuration to `/usr/share/psd/browsers`
```
sudo nano /usr/share/psd/browsers/brave
```
```
DIRArr[0]="$HOME/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser"
PSNAME="brave"
```
The above path is for Brave flatpak. If you installed Brave as a system package, the path will be different, but you can simply look it up.

Add this to psd config at `~/.config/psd/psd.conf`, uncomment the `browsers=()` line and add `brave` between the brackets.

Add an OpenRC service
```
sudo nano /etc/user/init.d/psd
```
```
#!/sbin/openrc-run

description="Profile Sync Daemon"

start() {
    ebegin "Starting profile-sync-daemon"
    /usr/bin/psd resync
    eend $?
}

stop() {
    ebegin "Stopping profile-sync-daemon"
    /usr/bin/psd unsync
    eend $?
}
```
```
sudo chmod +x /etc/user/init.d/psd
```
Start the service
```
rc-update -U add psd
rc-service -U start psd
```
Now check if everything is working properly with
```
psd parse
```
It should say something like this
```
Profile-sync-daemon v7.04

 service manager: OpenRC --user
 service state:   active
 resync-timer:    n/a
 sync on sleep:   disabled

Psd will manage the following per /home/hoangbui/.config/psd/psd.conf:

 browser/psname:  brave/brave
 owner/group id:  hoangbui/1000
 sync target:     /home/hoangbui/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser
 tmpfs dir:       /run/user/1000/psd/hoangbui-brave
 profile size:    1.2G
 recovery dirs:   none
```
Since we use OpenRC, the function of auto-sync to disk every hour won't work. We can trigger that manually with `psd reync`. I don't feel the need to setup a timer for this for now.

If you are using Brave flatpak, there is one last step to grant Brave permission to access the RAM folder that `psd` uses 
```
flatpak override --user \
  --filesystem=/run/user/1000/psd \
  com.brave.Browser
```

### Mount Internal NTFS SATA SSDs for TRIM support

This is a sightly niche use case, but applicable to people who used to have Windows and don't want to migrate all of their data NTFS drives to ext4. 

By default, Artix doesn't come with a tool to automatically insert fstab entries. KDE provide a GUI auto-mount functionality, but there is no configurability. I also found that `discard` is not enabled using that option, so we might not have TRIM support at all.

To resolve that:
- I disabled KDE auto-mount for these drives.
- While the drives are still mounted, find out their UUIDs with the `sudo blkid` command
- Manually craft `/etc/fstab` entries. For example, mine looks like this
```
UUID=04D6C700D6C6F14A  /mnt/Programs  ntfs3  rw,noatime,uid=1000,gid=1000,umask=022,windows_names,discard,nofail,nodev,nosuid  0  0
UUID=01D2BA90DA071580  /mnt/Data  ntfs3  rw,noatime,uid=1000,gid=1000,umask=022,windows_names,discard,nofail,nodev,nosuid  0  0
UUID=8A9E6A629E6A4733  /mnt/Work  ntfs3  rw,noatime,uid=1000,gid=1000,umask=022,windows_names,discard,nofail,nodev,nosuid  0  0
```
- Manually create the folders on `/mnt` with `mkdir`
- Unmount those drives, then remount them with `sudo mount -a` to check if they work.
- In my case, I need to symlink them to `/run/media/hoangbui`, because my other programs are expecting this path. So I add a script to `/etc/local.d`, like so
```
sudo nano /etc/local.d/hoangbui-mount-compat.start
```
```
mkdir -p /run/media/hoangbui
ln -s /mnt/Programs /run/media/hoangbui/Programs
ln -s /mnt/Data /run/media/hoangbui/Data
ln -s /mnt/Work /run/media/hoangbui/Work
```
Then make it executable
```
sudo chmod +x /etc/local.d/hoangbui-mount-compat.start
```
This will run after the drives are mounted and make sure my programs still work. In the future if I bother to fix the paths in the config of those programs, I can then remove this script.
- It is possible that `localmount` is not even running by default, so add it
```
sudo rc-update add localmount default
```
### Merge video files without reencoding
Sometimes we just want to merge video files without reencoding. Using something like kdenlive or DaVinci Resolve will reencode the video and takes a lot of time.

To do this, we can use `ffmpeg`.

Create a text file (list.txt) with the paths:
```
file 'video1.mp4'
file 'video2.mp4'
```

Run the command:
```
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4
```
