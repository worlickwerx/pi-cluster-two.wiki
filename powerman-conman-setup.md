# Installing powerman and conman

[powerman](https://github.com/chaos/powerman) and [conman](https://github.com/dun/conman) are useful tools for centralized cluster power and console management.  `bramble` has helper programs for them to use the cluster CAN bus.

## conman

Install the debian-packaged version of conman:
```
# apt install conman
```
Create `/etc/conman.conf` for an 8 slot system:
```
server logdir="/var/log/conman"
server loopback=on
server resetcmd="/usr/local/bin/powerman --cycle %N"
#
global log="console.%N"
global logopts="lock,nosanitize,notimestamp"
#
console name="picl0" dev="/usr/local/bin/bramble conman-helper 0"
console name="picl1" dev="/usr/local/bin/bramble conman-helper 1"
console name="picl2" dev="/usr/local/bin/bramble conman-helper 2"
console name="picl3" dev="/usr/local/bin/bramble conman-helper 3"
console name="picl4" dev="/usr/local/bin/bramble conman-helper 4"
console name="picl5" dev="/usr/local/bin/bramble conman-helper 5"
console name="picl6" dev="/usr/local/bin/bramble conman-helper 6"
console name="picl7" dev="/usr/local/bin/bramble conman-helper 7"
```
Enable conman to start automatically
```
# systemctl start conman
# systemctl enable conman
```
Now test
```
$ conman picl0

<ConMan> Connection to console [picl0] opened.

picl0 login: 
```

## powerman

The version of powerman available in debian at the moment is too old, so powerman should be installed from git or a current release tarball.  The following installs powerman to a `${prefix}` of `/usr/local`:
```
# apt install build-essentials git bison flex
$ ./autogen.sh # if git, not needed for dist tarball
$ ./configure
$ make
$ make check
# make install
```