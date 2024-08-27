```
apt-get install build-essential fakeroot devscripts libelf-dev bison flex libssl-dev zstd
wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.4.230.tar.xz
tar xvf linux-5.4.230.tar.xz
cd linux-5.4.230
wget https://github.com/Ysurac/openmptcprouter/raw/develop/root/target/linux/generic/hack-5.4/690-mptcp_v0.96.patch
patch -p1 < 690-mptcp_trunk.patch
wget https://www.openmptcprouter.com/kernel/config-5.4-mptcp
mv config-5.4-mptcp .config

#fakeroot make-kpkg --initrd --append-to-version=-mptcp kernel-image kernel-headers kernel-source -j2
make deb-pkg -j2 LOCALVERSION=-mptcp KDEB_PKGVERSION=$(make kernelversion)-1.9
```