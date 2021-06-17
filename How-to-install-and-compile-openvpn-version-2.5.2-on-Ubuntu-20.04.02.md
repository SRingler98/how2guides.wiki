1. Remove previous version of openvpn.

Make sure that the previous version(s) of openvpn are deleted or are removed from system.

     sudo apt remove openvpn


---
2. Download and install GCC and libraries needed to compile


GCC for ubuntu:

    sudo apt install build-essential


Libraries needed to compile:


    sudo apt-get install libssl-dev liblzo2-dev libpam0g-dev


---
3. Download OpenVPN version wanted


In this case we want the latest which is version 2.5.2.


     curl -o openvpn-2.5.2.tar.gz https://swupdate.openvpn.org/community/releases/openvpn-2.5.2.tar.gz


---
4. Unzip the archive

Unzip the archive into it's own directory.

    tar -xf openvpn-2.5.2.tar.gz


---
5. CD into archive

Change Directories into the unarchive.

    cd openvpn-2.5.2


---
6. run configure

Run the configure file to ensure that the make file works.

    sudo ./configure


---
7. make

Run the make file to start compilation.

    sudo make


---
8. make install

Run Make Install to install the compiled code.

    sudo make install


---
9. Reboot system (optional)

Not needed but might help ensure OpenVPN is compiled and installed.

    sudo reboot


---
10. Finished


That’s all OpenVPN v.2.5.2 should now be installed and good to run

Testing Version and output:

    shawn@shawn-VirtualBox:~$ openvpn --version
    OpenVPN 2.5.2 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [MH/PKTINFO] [AEAD] built on Jun 16 2021
    library versions: OpenSSL 1.1.1f  31 Mar 2020, LZO 2.10
    Originally developed by James Yonan
    Copyright (C) 2002-2018 OpenVPN Inc <sales@openvpn.net>
    Compile time defines: enable_async_push=no enable_comp_stub=no enable_crypto_ofb_cfb=yes enable_debug=yes enable_def_auth=yes enable_dlopen=unknown enable_dlopen_self=unknown enable_dlopen_self_static=unknown enable_fast_install=needless enable_fragment=yes enable_iproute2=no enable_libtool_lock=yes enable_lz4=yes enable_lzo=yes enable_management=yes enable_multihome=yes enable_pam_dlopen=no enable_pedantic=no enable_pf=yes enable_pkcs11=no enable_plugin_auth_pam=yes enable_plugin_down_root=yes enable_plugins=yes enable_port_share=yes enable_selinux=no enable_shared=yes enable_shared_with_static_runtimes=no enable_small=no enable_static=yes enable_strict=no enable_strict_options=no enable_systemd=no enable_werror=no enable_win32_dll=yes enable_x509_alt_username=no with_aix_soname=aix with_crypto_library=openssl with_gnu_ld=yes with_mem_check=no with_sysroot=no

