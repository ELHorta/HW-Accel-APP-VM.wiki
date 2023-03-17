Create SD with etcher, from:


Download this image (the actual image on Ubuntu website does not work):

[ZCU 104 + Ubuntu 22.04](https://drive.google.com/file/d/1g7Jg-5Ato3a2RrceMUtkCQGb31-4OeyH/view?usp=share_link)


Write the image to the SD Card using a tool such as Balena Etcher, Win32 Disk Imagert, etc,

Prepare the ZCU104 board for the first boot:
- connect the power adapter
- connect the USB UART cable
- insert the SD Card
- connect the ethernet cable to a network with internet access


Power on the ZCU104 board and wait for Ubuntu to boot.

The first login credentials are:

Username = ubuntu ; password = ubuntu

You will be asked to change the password after the first login.



Install updates
sudo apt-get update

Install QEMU
sudo apt install qemu-system-arm

Install CPU Checker
sudo apt install cpu-checker

Verify if Virtualization Technology is enabled
sudo kvm-ok

You must receive the following:
INFO: /dev/kvm exists
KVM acceleration can be used


Install CMAKE
sudo apt install cmake

Install TREE
sudo apt install tree
