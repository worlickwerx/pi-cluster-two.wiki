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
# cp /usr/local/lib/systemd/system/powerman.service /etc/systemd/system/powerman.service
```
And hand edit the pats in the `powerman.service` file to point to `/usr/local` if necessary, e.g.
```
[Unit]
Description=PowerMan
After=syslog.target network.target

[Service]
Type=forking
PrivateTmp=yes
User=daemon
Group=daemon
ExecStart=/usr/local/sbin/powermand
PIDFile=/usr/local/var/run/powerman/powermand.pid

[Install]
WantedBy=multi-user.target
```
Copy the bramble device file from the `pi-cluster-two` git project:
```
# cp bramble/etc/bramble.dev /usr/local/etc/powerman/
```
Create `/usr/local/etc/powerman/powerman.conf`, being careful to omit self!
```
include "/usr/local/etc/powerman/bramble.dev"

device "picl" "bramble" "/usr/local/bin/bramble powerman-helper |&"
#node "picl[1-7]" "picl" "[1-7]"
node "picl2" "picl" "2"
```
Enable the service
```
# systemctl start powerman
# systemctl enable powerman
```
Test
```
$ pm -q
on:      
off:     picl2
unknown: 
$ pm -1 picl2
Command completed successfully
$ pm -q
on:      picl2
off:     
unknown: 
```