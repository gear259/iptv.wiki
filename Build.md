# **Building IPTV**

**NOTES**
Following code is based on Ubuntu 18.  Adjust for your OS environment accordingly.  
Your platform can be Virtual Machine or VPS.
If running from Virtual Machine, it is best to run ifconfig to get the machine IP and SSH to the machine rather than use Vbox console.  This allows easy copy of commands.

## **1. Prerequisite**
Clean installation of Linux Server: Ubuntu, Debian, AWS (EC2), Fedora, Centos
log in as root (su root)

## **2. Prepare Dependencies **
apt-get update && apt-get upgrade
apt-get install python3, python3-setuptools, git

## 3. Download iptv package from git:
git clone https://github.com/fastogt/iptv && cd iptv && git submodule update --init --recursive && cd build

## 4. Install FastoGT python scripts:
git clone https://github.com/fastogt/pyfastogt && cd pyfastogt && python3 setup.py install && cd ../ && rm -rf pyfastogt

## 5. Build environment (this take a long time):
./iptv/build/build_env.py && echo "build finished!"

## 6. Get the license key:
license_gen

## 7. Build service:
./build.py release 0e4eb3ea92572a4ad627ad27e4a2c14d92916aa2f97b26ada8d108ebd22879d0

Note: value 0e4eb3ea92572a4ad627ad27e4a2c14d92916aa2f97b26ada8d108ebd22879d0 should be changed to license_gen output

## 8. Create user:
useradd -m -U -d /home/iptv_cloud iptv_cloud -s /bin/bash

## 9. Enable and start service:
systemctl enable streamer_service.service && systemctl start streamer_service.service

