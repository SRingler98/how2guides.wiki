1. Remove previous version

make sure all previous version of openvpn are deleted or are removed from system

     sudo apt remove openvpn


---
2. download and install GCC and libraries needed


GCC for ubuntu:

    sudo apt install build-essential


Libraries needed to compile


    sudo apt-get install libssl-dev liblzo2-dev libpam0g-dev


---
3. Download openvpn version wanted


In this case we want the latest which is version 2.5.2.


     curl -o openvpn-2.5.2.tar.gz https://swupdate.openvpn.org/community/releases/openvpn-2.5.2.tar.gz


---
4. unzip the archive

Unzip the archive into it's own directory

    tar -xg openvpn-2.5.2.tar.gz


---
5. cd into archive

Change Directories into the unarchive 

    cd openvpn-2.5.2


---
6. run configure

Run the configure file to ensure that the make file works

    sudo ./configure


---
7. make

Run the make file to start compilation.

    sudo make


---
8. make install

Run Make Install to install the compiled code

    sudo make install


---
9. reboot system (optional)

Not needed but might help ensure openvpn is compiled and isntalled

    sudo reboot


---
10. finished


That’s all openvpn v.2.5.2 should now be installed and good to run
