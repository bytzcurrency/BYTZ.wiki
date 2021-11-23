Creating Debian Instance in Google Cloud
----------------------------------------
### Select `VM Instances` from the Compute Engine Manu
![](gcloud-build/gcloud1.png)<br>
### Select `Create Instance` from the VM Instances page
![](gcloud-build/gcloud2.png)<br>
### Name your VM, select the region and the CPU Configutation
![](gcloud-build/gcloud3.png)<br>
### Scroll down to "Boot Disk" and select `Change`
![](gcloud-build/gcloud4.png)<br>
### Select `Debian GNU/Linux 11 (bullseye)` and change the size of the disk (100 GB + Recommended) then click on `Select`
![](gcloud-build/gcloud5.png)<br>
### Select the dropdown for `Networking, Disks, Security, Management, Sole Tenancy`
![](gcloud-build/gcloud6.png)<br>
### In `SSH Keys` click on `Add Item`
![](gcloud-build/gcloud7.png)<br>
###  Enter your entire public SSH Key
![](gcloud-build/gcloud8.png)<br>
### Click on `Create` and wait until your VM creates
![](gcloud-build/gcloud9.png)<br>
### Once your VM has created it will start automatically. SSH in to the Public IP shown for it
![](gcloud-build/gcloud10.png)<br>