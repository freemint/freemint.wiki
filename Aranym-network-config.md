---
title: Aranym-network-config
permalink: wiki/Aranym-network-config/
layout: wiki
---

The following information is based on the original AFROS/Ararnym texts
for how to setup TUN/TAP on non Debian/Ubuntu based distributions. It
was cross referenced to the "Hercules version 3: TCP/IP networking with
Hercules" document on OS/390, which uses the same principle
(http://www.hercules-390.org/herctcp.html) but describes Linux 2.2, 2.4,
2.6 kernal installations (note: the CTCA ip address is equal to the
Aranym ip address 192.168.251.2 mentioned below).

The reason for this document is to clarify NON-debian/Ubuntu network
configurations. There is a lot of info available for TUN/TAP setups, but
is is not very clear, and I was unable to get it to work correctly (even
on the official AFROS boot disk). This documentation is to fill those
gaps, and to show (clarify) configuration on both PCLinuxOS and Mandriva
(and RedHat) installs (and RedHat), and also the default AFROS boot CD,
including wifi (WAN0) connections.

The other reason was to make internet accessable to Aranym for other
users (ie. system wide), not just the primary user (as described in the
original AFROS documentation). Obviously an AFROS/Aranym username may be
nessecary if multiple users are accessing Aranym at the same time, but
the following works (for burners group). Try defining tap1 for second
login name (of the same group) appropriate ip changes for that (and
later) users, from within a script.

My internet/network connection is a static IP address. Most
internet/network connections are dynamic (including wifi), mine is not
(wifi is also static).

The TUN/TAP ip address is not the one ETH0 has. It is a virtual ip
bridge or point-to-point network connection within the machine itself,
where adding the relavent iptables entry makes it available to the rest
of the network via EHT0 (your primary network connection, which may be
WAN0 for wireless internet, instead of ETH0).

### Definitions:

-   YOUR\_LOGIN\_NAME = the username you login as (AFROS is root). mine
    was burner
-   LOGIN\_USER\_GROUP = the group you username belongs too (AFROS is
    root). mine was burners
-   LOCAL\_IP\_ADDRESS = the IP address of your primary internet
    connection (ETH0 or WAN0). mine was ETH0=192.168.1.213 and
    WAN0=192.168.1.54
-   x.x.x = in my case 192.168.1 (in output from route & ifconfig)
-   xxxxx = in my case burners (in output from ls)

#### As root in host OS (su):

``` bash
modprobe tun
chown root:LOGIN_USER_GROUP /dev/net/tun
chmod 0660 /dev/net/tun
tunctl -t tap0 -u YOUR_LOGIN_NAME
ifconfig tap0 192.168.251.1 pointopoint 192.168.251.2 netmask 255.255.255.255  mtu 1500 up
route add 192.168.251.1 gw LOCAL_IP_ADDRESS
iptables -t nat -A POSTROUTING -s 192.168.251.2 -j MASQUERADE
echo 1 > /proc/sys/net/ipv4/ip_forward
```

for copying and paste use this line (not the one above):

``` bash
ifconfig tap0 192.168.251.1 pointopoint 192.168.251.2 netmask 255.255.255.255 mtu 1500 up
```

Before running Aranym (AFROS) set the following in config (in a 0.9.8
build this is ~/.aranym/config by default, in the current AFROS live CD
its /root/afros/config):

``` bash
[ETH0]
Type = ptp
Tunnel = tap0
HostIP = 192.168.251.1
AtariIP = 192.168.251.2
Netmask = 255.255.255.0
MAC = 00:41:45:54:48:30
```

If running multiple aranym instances, a unique MAC address should be
used in each config and Aranym should be started with THAT config
specific to the user it was created for (to avoid network conflicts and
allow multiple instances to gain network and internet access). After
booting AFROS, first click TosWin2 then File/Open Shell, and type the
following:

``` bash
cd /bin
netsetup.sh
```

That will setup the network for Aranym to use, but before it can be
used, make sure /etc/resolv.conf looks like the following:

``` bash
nameserver 192.168.1.1
```

Change the IP address (192.168.1.1) to the IP address of your NameServer
(and Gateway, as mine is). The principle here is that the nameserver on
both your host OS and Aranym/AFROS must be the same, so look in
/etc/resolv.conf on your host os:

``` bash
cat /etc/resolv.conf
```

In the current AFROS live CD, the are other info in there as well, to
simplify things, you may delete the other lines, or use multiple
nameserver entries as requires (one per line, in order of preference)

### F.A.Q.

**What to do if TUN/TAP doesn't work:**

Check the following on the host OS side (not in Aranym/AFROS)...

1.  Enter the command:

``` bash
ls -l /dev/tun0 /dev/net/tun
```

For Linux 2.6, the response should be:

``` bash
ls: /dev/tun0: No such file or directory
crw-rw---- 1 root xxxxx 10, 200 Sep 13 07:06 /dev/net/tun
```

For Linux 2.4, the response should be:

``` bash
ls: /dev/tun0: No such file or directory
crw-rw---- 1 root xxxxx 10, 200 Sep 13 07:06 /dev/net/tun
```

For Linux 2.2, the response should be:

``` bash
crw-rw---- 1 root xxxxx 90, 0 Feb 3 2001 /dev/tun0
ls: /dev/net/tun: No such file or directory
(xxxxx should be the group of the username you login in as).
```

1.  verify that you have your underlying network stuff up and ready to
    roar:

``` bash
    [root]# ifconfig
eth0      Link encap:Ethernet  HWaddr 00:12:34:56:78:9A
          inet addr:LOCAL_IPADDRESS  Bcast:x.x.x.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
tap0      Link encap:Ethernet
          inet addr:192.168.251.1  Bcast:192.168.251.255  Mask:255.255.255.255
          UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1500  Metric:1
[root]# netstat -in
Kernel Interface table
Iface   MTU Met   RX-OK RX-ERR RX-DRP RX-OVR   TX-OK TX-ERR TX-DRP TX-OVR Flg
eth0   1500   0     201      0      0      0     196      0      0      0 BMRU
lo0   16436   0    1690      0      0      0    1690      0      0      0 LRU
tap0   1500   0       0      0      0      0       0      0      0      0 BMRU
[root]# netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref  Use Iface
192.168.251.2   0.0.0.0         255.255.255.255 UGH   0      0      0 tap0
192.168.251.1   x.x.x.213       255.255.255.255 UGH   0      0      0 eth0
x.x.x.0         0.0.0.0         255.0.0.0       U     0      0      0 eth0
127.0.0.0       0.0.0.0         255.0.0.0       U     0      0      0 lo
0.0.0.0         x.x.x.1         0.0.0.0         UG    0      0      0 eth0
    (0.0.0.0 may be * under Gateway)
```

1.  The output of the command below should show "1". If it doesn't, it
    won't forward (==route) packets at all.

``` bash
`cat /proc/sys/net/ipv4/ip_forward`
```

1.  Is the TUN/TAP driver loaded?

``` bash
`cat /proc/sys/net/ipv4/ip_forward`
```

TUN/TAP compiled into the kernel (\`make menuconfig\`) look for
"CONFIG\_TUN=m" in /usr/src/linux \`lsmod\` after starting aranym should
show tun 3456 2 (autoclean)

</source>
1.  In syslog, Look for

``` bash
`cat /proc/sys/net/ipv4/ip_forward`
```

Dec 14 16:47:19 wie kernel: Universal TUN/TAP device driver 1.3
(C)1999-2000 Maxim Krasnyansky

</source>

