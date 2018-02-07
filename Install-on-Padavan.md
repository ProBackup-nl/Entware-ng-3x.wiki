## Disable built-in entware-ng
In [Padavan RT-N56U firmware](https://bitbucket.org/padavan/rt-n56u) there is a built-in script that installs Entware-ng. We need to disable that, to install Entware-3x manually.

Before installation, make sure that on the tab "_Advanced Settings > USB Application > Common Setting_" at the drop-down list "_Allow Run Optware?_", option "_No_" is selected.

Prepare the media according to [the instructions formatting the USB disk drive on the router with Padavan firmware](https://bitbucket.org/padavan/rt-n56u/wiki/EN/HowToConfigureEntware#markdown-header-using-the-router-to-format-the-disk-drive) until (not including) section "_Using Entware_".

After the media with the correct file system (ext2, ext3 or ext4) is connected to the router and mounted, create the `/opt/bin` folder and the `/opt/bin/opkg` file on it. If the label of the sda1 section is "_Main_", the corresponding command is:

    # mkdir -p /media/Main/opt/bin;touch /media/Main/opt/bin/opkg

This will block the installation of Entware-ng.

Now "_Enable Entware_" in the web interface ("_USB Applications > General Settings > Enable Optware? - Entware_"). Restart (`reboot`) the router, and check (`mount`) that the drive is mounted in `/opt`:
    
    /opt/home/admin # mount | grep /opt
    /dev/sda1 on /opt type ext4 (rw,noatime,data=ordered)

Delete the file created by the firmware scripts:

    # rm /opt/etc/profile

## Optional install entware-3x
The command is recommended for unification with Entware-3x installations on other devices. The action is not mandatory.

We can install Entware. For a standard installation:

    # wget -O - http://entware-3x.zyxmon.org/binaries/mipsel/installer/install_std.sh | /bin/sh

To install the recommended alternative:

    # wget -O - http://entware-3x.zyxmon.org/binaries/mipsel/installer/install_alt.sh | /bin/sh

### Difference between entware-3x standard and alternative installation
Standard will try to symlink /opt/etc/{passwd|group|shells|shadow|gshadow} to their /etc counterparts. 

Alternative installation will always install a separate version of /opt/etc/{passwd|group|shells} (no symbolic linking here). Alternative installation will completely skip /opt/etc/{shadow|gshadow}.

## Optional install openssh server
In case you used the alternative installation, it is recommended to install ssh server openssh. Read the [brief instructions below heading "_Installing openssh (Entware)_"](https://translate.google.com/translate?sl=ru&tl=en&js=y&prev=_t&hl=en&ie=UTF-8&u=http%3A%2F%2Fforums.zyxmon.org%2Fviewtopic.php%3Fp%3D15556%23p15556#p15572). Restart (`reboot`) the router, then use port 2222 for ssh, `root` login, password `12345`. You can change the password after login, add additional users.

Set the time zone for your region (see the FAQ in the topic). For Amsterdam it is done this way:

    # ln -sf /opt/share/zoneinfo/Europe/Amsterdam /opt/etc/localtime

The installation is complete.

## Ignore
The installation script ends with two instructions:

  1. > Add /opt/bin & /opt/sbin to your PATH variable
  2. > Add '/opt/etc/init.d/rc.unslung start' to startup script for Entware-3x services to start

These instructions can be ignored for padavan firmware because the build-in `/usr/bin/opt-start.sh` already extends PATH and start all services named `S*` in directory `/opt/etc/init.d`.
    