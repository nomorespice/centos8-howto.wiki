> This document assumes that:
> - you installed the CentOS 8 x64 Operating System according to [How to install CentOS 8 via kickstart](https://github.com/nomorespice/centos8-howto/wiki/How-to-install-CentOS-8-via-kickstart)
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install the required software

```bash
dnf --enablerepo=PowerTools -y install bison flex libpcap-devel pcre-devel openssl-devel libdnet-devel libtirpc-devel libtool nghttp2 libnghttp2-devel
mkdir /var/src
```

### Download, compile and install the Snort Data Aquisition Library (DAQ)

```bash
cd /var/src
wget https://snort.org/downloads/snort/daq-2.0.7.tar.gz
tar zxvf daq-2.0.7.tar.gz
cd daq-2.0.7
autoreconf -f -i
./configure
make
make install
```