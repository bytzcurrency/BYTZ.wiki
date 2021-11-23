Create Debian VM using VMWare
=============================

* ### Download the most recent Debian ISO from [https://www.debian.org/download](https://www.debian.org/download) (Version 11 at the time of writing)

* ### Start VMWare Workstation and click on Create a New Virtual Machine

![VMWare New](vmware-wizard-debian/create_new.png)

* ### On the next screen select Custom Configuration

![wizard1](vmware-wizard-debian/wizard1.png)

* ### Select the machine capability (in this case Workstation 16.x)

![wizard2](vmware-wizard-debian/wizard2.png)

* ### Browse to the location you saved the Debian iso file and select it here

![wizard3](vmware-wizard-debian/wizard3.png)

* ### Select guest operating system as Linux and select the most recent version of Debian (in this case 10)

![wizard4](vmware-wizard-debian/wizard4.png)

* ### Give the Virtual Machine a name (Debian 11.x 64-bit used here)

![wizard5](vmware-wizard-debian/wizard5.png)

* ### Select the number of processors for the virtual machine (4 in this case)

![wizard6](vmware-wizard-debian/wizard6.png)

* ### Select the amount of memory for this machine (4Gb shown here)

![wizard7](vmware-wizard-debian/wizard7.png)

* ### Set the networking type (NAT is the default)

![wizard8](vmware-wizard-debian/wizard8.png)

* ### Leave the I/O controller as LSI Logic (unless you have a good reason to change it)

![wizard9](vmware-wizard-debian/wizard9.png)

* ### The disk type should stay as SCSI

![wizard10](vmware-wizard-debian/wizard10.png)

* ### Select "Create a new virtual disk"

![wizard11](vmware-wizard-debian/wizard11.png)

* ### Set the disk capacity you want (512 GB shown here for reference)

![wizard12](vmware-wizard-debian/wizard12.png)

* ### Specify the name you want to use for the disk file

![wizard13](vmware-wizard-debian/wizard13.png)

* ### Check the settings and click Finish

![wizard finish](vmware-wizard-debian/wizard14.png)

* ### The system will now reboot using the downloaded Debian ISO file

# Install Debian on the Virtual Machine
----------------------------------------

* ### Select Install from the boot menu. We do not need to install the graphical environment

![setup1](setup-debian/setup1.png)

* ### Select your preferred language to install (English shown)

![setup2](setup-debian/setup2.png)

* ### Select your location (United States shown)

![setup3](setup-debian/setup3.png)

* ### Select the keyboard to use (American English shown)

![setup4](setup-debian/setup4.png)

* ### Wait for the installer components to load

![setup5](setup-debian/setup5.png)

* ### Give the system a hostname

![setup6](setup-debian/setup6.png)

* ### Give the system a domain name

![setup7](setup-debian/setup7.png)

* ### Set the root password

![setup8](setup-debian/setup8.png)

* ### Confirm the root password

![setup9](setup-debian/setup9.png)

* ### Create a new user which will be used for gitian building

![setup10](setup-debian/setup10.png)

* ### Set the new user's username

![setup11](setup-debian/setup11.png)

* ### Create a password for the new user

![setup12](setup-debian/setup12.png)

* ### Confirm the password for the new user

![setup13](setup-debian/setup13.png)

* ### Select your timezone

![setup14](setup-debian/setup14.png)

* ### Partition the disk (Guided - use entire disk recommended)

![setup15](setup-debian/setup15.png)

* ### Select the new disk  to partition

![setup16](setup-debian/setup16.png)

* ### Select "All files in one partition"

![setup17](setup-debian/setup17.png)

* ### Select "Finish partitioning and write changes to disk"

![setup18](setup-debian/setup18.png)

* ### Select "Yes" to write the changes to the disk

![setup19](setup-debian/setup19.png)

* ### Wait for the base system to be installed

![setup20](setup-debian/setup20.png)

* ### Select "No" when asked for extra installation media

![setup21](setup-debian/setup21.png)

* ### Select your location to find a package repository close to you (United States shown)

![setup22](setup-debian/setup22.png)

* ### Select a package mirror from the list

![setup23](setup-debian/setup23.png)

* ### Configure a proxy if needed

![setup24](setup-debian/setup24.png)

* ### Wait for the package manager to configure itself

![setup25](setup-debian/setup25.png)

* ### Make your choice whether to participate in the package usage survey

![setup26](setup-debian/setup26.png)

* ### Make sure to select ssh server here so you can log in to your system and deselect Debian Desktop Environment and GNOME

![setup27](setup-debian/setup27.png)

* ### Wait for the software to install

![setup28](setup-debian/setup28.png)

* ### Select "Yes" here to set up the boot loader

![setup29](setup-debian/setup29.png)

* ### Select "/dev/sda" to install the boot loader on

![setup30](setup-debian/setup30.png)

* ### Wait for the installation to complete

![setup31](setup-debian/setup31.png)

* ### Installation is now complete

![setup32](setup-debian/setup32.png)

* ### Choose continue to boot into your Debian Operating System

* ### Log in to your new debian install as your chosen user and note the ip address using the command "ip -4 addr" at the command prompt then shut down the system

![setup33](setup-debian/setup33.png)

* ### From the VMWare Main menu select Edit -> VIrtual Network Editor, select vmnet8 NAT and click on  NAT Settings

![setup34](setup-debian/setup34.png)

* ### Enter your sudo password to get to the NAT settings

![setup35](setup-debian/setup35.png)

* ### Click "Add"

![setup36](setup-debian/setup36.png)

* ### Enter the Port you want to use on the local system, the IP address you noted for the vitual machine and the ssh port (22) that you want forwarded to your local machine, click "Save"

![setup37](setup-debian/setup37.png)

* ### Click "Save"

![setup38](setup-debian/setup38.png)

* ### Restart your VM and you can ssh in to it using ssh *user*@localhost -p *port*

