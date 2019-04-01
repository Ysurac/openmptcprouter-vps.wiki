```
apt-get install build-essential fakeroot devscripts libelf-dev
wget https://github.com/multipath-tcp/mptcp/archive/mptcp_v0.94.zip
unzip mptcp_v0.94.zip
cd mptcp-mptcp_v0.94
wget https://www.openmptcprouter.com/kernel/config-4.14-mptcp
mv config-4.14-mptcp .config
fakeroot make-kpkg --initrd --append-to-version=-mptcp kernel-image kernel-headers -j2
```