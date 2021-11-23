Table of Contents
------------------

- [Setting up Debian for Gitian building](#setting-up-debian-for-gitian-building)
- [Installing Gitian](#installing-gitian)
- [Setting up the Gitian image](#setting-up-the-gitian-image)


Setting up Debian for Gitian building
--------------------------------------

In this section we will be setting up the Debian installation for Gitian building.
We assume that a user `gitian` was previously added.<br>
ssh into your vm as user `gitian`<br><br>
Install git and wget on the VM

```bash
sudo apt-get -y install git wget
```

Set up LXC and the rest with the following, which is a complex jumble of settings and workarounds:

```bash
sudo -s
# the version of lxc-start in Debian needs to run as root, so make sure
# that the build script can execute it without providing a password
echo "%sudo ALL=NOPASSWD: /usr/bin/lxc-start" > /etc/sudoers.d/gitian-lxc
echo "%sudo ALL=NOPASSWD: /usr/bin/lxc-execute" >> /etc/sudoers.d/gitian-lxc
# make sure that USE_LXC is always set when logging in as gitian,
# and configure LXC BRIDGE interface
echo 'export USE_LXC=1' >> /home/gitian/.profile
echo 'export LXC_BRIDGE="br0"' >> /home/gitian/.profile
sudo reboot
```

At the end Debian is rebooted to make sure that the changes take effect. The steps in this
section only need to be performed once.

**Note**: When sudo asks for a password, enter the password for the user `gitian` not for `root`.

Installing Gitian
------------------

Re-login as the user `gitian` that was created during installation.
The rest of the steps in this guide will be performed as that user.

**Note**: If sudo asks for a password, enter the password for the user `gitian` not for `root`.

Clone the git repositories for BYTZ and Gitian.

```bash
git clone https://github.com/devrandom/gitian-builder.git
git clone https://github.com/bytzcurrency/bytz
git clone https://github.com/bytzcurrency/gitian.sigs.git
git clone https://github.com/bytzcurrency/bytz-detached-sigs.git
mkdir -p gitian-builder/inputs
cd gitian-builder/inputs
wget https://<url and path to MAC OSX SDK>/MacOSX10.11.sdk.tar.xz
cd -
```

Setting up the Gitian image
-------------------------

Gitian needs a virtual image of the operating system to build in.
Currently this is Ubuntu Bionic x86_64.
This image will be copied and used every time that a build is started to
make sure that the build is deterministic.
Creating the image will take a while, but only has to be done once.

Execute the following as user `gitian`:

```bash
bytz/contrib/gitian-builder.py -S
```

There will be a lot of warnings printed during the build of the image. These can be ignored.

**Note**: If sudo asks for a password, enter the password for the user `gitian` not for `root`.
