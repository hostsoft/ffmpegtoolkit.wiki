
# Prerequisites
> first prerequisites for new system

## Disable Selinux

```bash
/usr/sbin/getenforce
sed -i s/SELINUX=enforcing/SELINUX=disabled/g /etc/selinux/config
sed -i s/SELINUX=permissive/SELINUX=disabled/g /etc/selinux/config
setenforce 0
```

## System / Package install/update
```shell
# Install Package
sudo /usr/bin/dnf config-manager --set-enabled PowerTools

sudo /usr/bin/dnf install -y epel-release

sudo /usr/bin/dnf install -y wget mlocate git gcc gcc-c++ make automake autoconf libtool \
pcre pcre-devel zlib zlib-devel openssl-devel wget vim \
python3 zip unzip bzip2 bzip2-devel expat-devel libuuid-devel \
gd gd-devel geoip-devel gettext-devel mhash.x86_64 libcurl-devel \
libxslt-devel bison patch cmake xz ssdeep ssdeep-devel yajl yajl-devel \
lmdb lmdb-devel doxygen libunwind libunwind-devel iftop tree net-tools lua-devel

# Install about kernel
sudo /usr/bin/dnf install -y kernel-headers kernel-devel kernel-tools \
dkms gcc libglvnd libglvnd-devel ncurses elfutils-libelf-devel libvdpau pkg-config

# Update System
sudo /usr/bin/dnf update -y

```

# Please Reboot System Now
# Please Reboot System Now
# Please Reboot System Now

