# Create LXD Instance

```bash
$ lsb_release -idc
Distributor ID: Ubuntu
Description:    Ubuntu 20.04.1 LTS
Codename:       focal
```

## ストレージプールの準備

```bash
$ sudo lvcreate --size 100G --name lv_lxd01 vg_vm01
```

## LXD のインストール

```bash
$ sudo snap install lxd --channel=4.0/stable
$ lxd --version
4.0.4
```

### 初期設定

```bash
$ sudo lxd init
Would you like to use LXD clustering? (yes/no) [default=no]: no
Do you want to configure a new storage pool? (yes/no) [default=yes]: yes
Name of the new storage pool [default=default]: default
Name of the storage backend to use (lvm, zfs, ceph, btrfs, dir) [default=zfs]: btrfs
Create a new BTRFS pool? (yes/no) [default=yes]: yes
Would you like to use an existing empty block device (e.g. a disk or partition)? (yes/no) [default=no]: yes
Path to the existing block device: /dev/vg_vm01/lv_lxd01
Would you like to connect to a MAAS server? (yes/no) [default=no]: no
Would you like to create a new local network bridge? (yes/no) [default=yes]: yes
What should the new bridge be called? [default=lxdbr0]: lxdbr0
What IPv4 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: auto
What IPv6 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: auto
Would you like LXD to be available over the network? (yes/no) [default=no]: no
Would you like stale cached images to be updated automatically? (yes/no) [default=yes] yes
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]: yes
config: {}
networks:
- config:
    ipv4.address: auto
    ipv6.address: auto
  description: ""
  name: lxdbr0
  type: ""
storage_pools:
- config:
    source: /dev/vg_vm01/lv_lxd01
  description: ""
  name: default
  driver: btrfs
profiles:
- config: {}
  description: ""
  devices:
    eth0:
      name: eth0
      network: lxdbr0
      type: nic
    root:
      path: /
      pool: default
      type: disk
  name: default
cluster: null
```

### 確認

```bash
$ lxc network list
+-----------------+----------+---------+-------------+---------+
|      NAME       |   TYPE   | MANAGED | DESCRIPTION | USED BY |
+-----------------+----------+---------+-------------+---------+
(..snip..)
+-----------------+----------+---------+-------------+---------+
| docker0         | bridge   | NO      |             | 0       |
+-----------------+----------+---------+-------------+---------+
| enp2s0          | physical | NO      |             | 0       |
+-----------------+----------+---------+-------------+---------+
| lxdbr0          | bridge   | YES     |             | 1       |
+-----------------+----------+---------+-------------+---------+
| virbr0          | bridge   | NO      |             | 0       |
+-----------------+----------+---------+-------------+---------+
(..snip..)
```
```bash
$ lxc network info lxdbr0 
Name: lxdbr0
MAC address: 00:16:3e:3b:b6:01
MTU: 1500
State: up

Ips:
  inet  10.129.195.1
  inet6 fd42:b783:772f:df72::1

Network usage:
  Bytes received: 0B
  Bytes sent: 0B
  Packets received: 0
  Packets sent: 0
```
```bash
$ ip addr show lxdbr0
19: lxdbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether 00:16:3e:3b:b6:01 brd ff:ff:ff:ff:ff:ff
    inet 10.129.195.1/24 scope global lxdbr0
       valid_lft forever preferred_lft forever
    inet6 fd42:b783:772f:df72::1/64 scope global 
       valid_lft forever preferred_lft forever
```

## インスタンスの作成

```bash
$ lxc launch ubuntu:20.04 lxd-ubu2004x01
Creating lxd-ubu2004x01
```

### 確認

```bash
$ lxc image list local:
+-------+--------------+--------+---------------------------------------------+--------------+-----------+----------+-----------------------------+
| ALIAS | FINGERPRINT  | PUBLIC |                 DESCRIPTION                 | ARCHITECTURE |   TYPE    |   SIZE   |         UPLOAD DATE         |
+-------+--------------+--------+---------------------------------------------+--------------+-----------+----------+-----------------------------+
|       | e0c3495ffd48 | no     | ubuntu 20.04 LTS amd64 (release) (20201210) | x86_64       | CONTAINER | 356.23MB | Jan 1, 2021 at 9:47am (UTC) |
+-------+--------------+--------+---------------------------------------------+--------------+-----------+----------+-----------------------------+
```
```bash
$ lxc list
+----------------+---------+----------------------+-----------------------------------------------+-----------+-----------+
|      NAME      |  STATE  |         IPV4         |                     IPV6                      |   TYPE    | SNAPSHOTS |
+----------------+---------+----------------------+-----------------------------------------------+-----------+-----------+
| lxd-ubu2004x01 | RUNNING | 10.129.195.85 (eth0) | fd42:b783:772f:df72:216:3eff:fe90:c997 (eth0) | CONTAINER | 0         |
+----------------+---------+----------------------+-----------------------------------------------+-----------+-----------+
```
```bash
$ lxc storage list
+---------+-------------+--------+-----------------------+---------+
|  NAME   | DESCRIPTION | DRIVER |        SOURCE         | USED BY |
+---------+-------------+--------+-----------------------+---------+
| default |             | btrfs  | /dev/vg_vm01/lv_lxd01 | 3       |
+---------+-------------+--------+-----------------------+---------+
```
```bash
$ lxc storage info default
info:
  description: ""
  driver: btrfs
  name: default
  space used: 1.08GB
  total space: 107.37GB
used by:
  images:
  - e0c3495ffd489748aa5151628fa56619e6143958f041223cb4970731ef939cb6
  instances:
  - lxd-ubu2004x01
  profiles:
  - default
```
```bash
$ lxc profile show default
config: {}
description: Default LXD profile
devices:
  eth0:
    name: eth0
    network: lxdbr0
    type: nic
  root:
    path: /
    pool: default
    type: disk
name: default
used_by:
- /1.0/instances/lxd-ubu2004x01
```
```bash
$ lxc exec lxd-ubu2004x01 -- /bin/bash
root@lxd-ubu2004x01:~# df -h /
Filesystem             Size  Used Avail Use% Mounted on
/dev/vg_vm01/lv_lxd01  100G  1.1G   98G   2% /
```
```bash
root@lxd-ubu2004x01:~# dpkg -l | grep ssh
ii  libssh-4:amd64                 0.9.3-2ubuntu2.1                  amd64        tiny C SSH library (OpenSSL flavor)
ii  openssh-client                 1:8.2p1-4ubuntu0.1                amd64        secure shell (SSH) client, for secure access to remote machines
ii  openssh-server                 1:8.2p1-4ubuntu0.1                amd64        secure shell (SSH) server, for secure access from remote machines
ii  openssh-sftp-server            1:8.2p1-4ubuntu0.1                amd64        secure shell (SSH) sftp server module, for SFTP access from remote machines
ii  ssh-import-id                  5.10-0ubuntu1                     all          securely retrieve an SSH public key and install it locally
```
```bash
root@lxd-ubu2004x01:~# curl http://www.goo.ne.jp/
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>301 Moved Permanently</title>
</head><body>
<h1>Moved Permanently</h1>
<p>The document has moved <a href="https://www.goo.ne.jp/">here</a>.</p>
</body></html>
root@lxd-ubu2004x01:~# 
root@lxd-ubu2004x01:~# exit
$ 
```
```bash

```

---

```bash
$ lxc image list images: alpine 3.12 amd64
or
$ lxc image list images: alpine 3.12 arm64
$ lxc launch images:alpine/3.12 lxd-bastionx04
Creating lxd-bastionx04
$ lxc image ls
+-------+--------------+--------+------------------------------------+--------------+-----------+--------+-----------------------------+
| ALIAS | FINGERPRINT  | PUBLIC |            DESCRIPTION             | ARCHITECTURE |   TYPE    |  SIZE  |         UPLOAD DATE         |
+-------+--------------+--------+------------------------------------+--------------+-----------+--------+-----------------------------+
|       | 8c6af8ace8b1 | no     | Alpine 3.12 amd64 (20210102_13:00) | x86_64       | CONTAINER | 2.40MB | Jan 3, 2021 at 2:29pm (UTC) |
+-------+--------------+--------+------------------------------------+--------------+-----------+--------+-----------------------------+
$ lxc ls
+----------------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
|      NAME      |  STATE  |         IPV4          |                     IPV6                      |   TYPE    | SNAPSHOTS |
+----------------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
| lxd-bastionx04 | RUNNING | 172.31.230.209 (eth0) | fd42:b783:772f:df72:216:3eff:febe:2b84 (eth0) | CONTAINER | 0         |
+----------------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
```
[lxd-bastionx-alpine.sh](./create-lxd-instance/lxd-bastionx-alpine.sh)
```bash
$ lxc file push ./lxd-bastionx-alpine.sh lxd-bastionx04/root/
$ lxc exec lxd-bastionx04 -- sh /root/lxd-bastionx-alpine.sh
$ lxc file push ~/.ssh/id_ed25519.pub lxd-bastionx04/home/alpine/.ssh/authorized_keys
$ lxc exec lxd-bastionx04 -- chmod 640 /home/alpine/.ssh/authorized_keys
```
```bash
$ lxc network list-leases lxdbr0
+----------------+-------------------+----------------+---------+
|    HOSTNAME    |    MAC ADDRESS    |   IP ADDRESS   |  TYPE   |
+----------------+-------------------+----------------+---------+
| lxd-bastionx04 | 00:16:3e:64:93:f0 | 10.129.195.213 | DYNAMIC |
+----------------+-------------------+----------------+---------+
| lxd-ubu2004x01 | 00:16:3e:90:c9:97 | 10.129.195.85  | DYNAMIC |
+----------------+-------------------+----------------+---------+
$ lxc exec lxd-bastionx04 -- ip addr show eth0
$ ssh -i ~/.ssh/id_ed25519.pem -l alpine 10.129.195.213
Enter passphrase for key '/home/you26/.ssh/id_ed25519.pem': 
Welcome to Alpine!

The Alpine Wiki contains a large amount of how-to guides and general
information about administrating Alpine systems.
See <http://wiki.alpinelinux.org/>.

You can setup the system with the command: setup-alpine

You may change this message by editing /etc/motd.

lxd-bastionx04:~$
lxd-bastionx04:~$ exit
$ 
```
```bash
$ lxc network set lxdbr0 ipv4.address 172.31.230.1/24
$ lxc network set lxdbr0 ipv4.dhcp.gateway 172.31.230.1
$ lxc network set lxdbr0 bridge.hwaddr 00:16:3e:1f:e6:01
$ lxc network set lxdbr0 ipv4.dhcp.ranges 172.31.230.129-172.31.230.239
$ lxc network set lxdbr0 dns.domain lxdbr0.local
```
```bash
$ lxc stop lxd-bastionx04
$ lxc network attach lxdbr0 lxd-bastionx04 eth0 eth0
$ lxc config device set lxd-bastionx04 eth0 ipv4.address 172.31.230.22
$ lxc config device show lxd-bastionx04
$ lxc start lxd-bastionx04
$ lxc list 
+----------------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
|      NAME      |  STATE  |         IPV4          |                     IPV6                      |   TYPE    | SNAPSHOTS |
+----------------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
| lxd-bastionx04 | RUNNING | 172.31.230.22 (eth0)  | fd42:b783:772f:df72:216:3eff:fe64:93f0 (eth0) | CONTAINER | 0         |
+----------------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
| lxd-ubu2004x01 | RUNNING | 172.31.230.161 (eth0) | fd42:b783:772f:df72:216:3eff:fe90:c997 (eth0) | CONTAINER | 0         |
+----------------+---------+-----------------------+-----------------------------------------------+-----------+-----------+
$ lxc config device add lxd-bastionx04 proxy-tcp49154 proxy listen=tcp:172.31.102.211:49154 connect=tcp:172.31.230.22:22 nat=true
$ lxc config device show lxd-bastionx04 
eth0:
  ipv4.address: 172.31.230.22
  name: eth0
  nictype: bridged
  parent: lxdbr0
  type: nic
proxy-tcp49154:
  connect: tcp:172.31.230.22:22
  listen: tcp:172.31.102.211:49154
  nat: "true"
  type: proxy
```
```bash
$ ssh -i ~/.ssh/id_ed25519.pem -l alpine 172.31.102.211 -p 49154
```

---

```bash
$ lxc image list images: alpine amd64 edge
+----------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
|        ALIAS         | FINGERPRINT  | PUBLIC |            DESCRIPTION             | ARCHITECTURE |      TYPE       |  SIZE   |         UPLOAD DATE          |
+----------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
| alpine/edge (3 more) | 2185625a3330 | yes    | Alpine edge amd64 (20210102_13:00) | x86_64       | CONTAINER       | 4.33MB  | Jan 2, 2021 at 12:00am (UTC) |
+----------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
| alpine/edge (3 more) | ca3831897ff8 | yes    | Alpine edge amd64 (20210102_13:00) | x86_64       | VIRTUAL-MACHINE | 94.38MB | Jan 2, 2021 at 12:00am (UTC) |
+----------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
$ lxc image list images: alpine arm64 edge
+----------------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
|           ALIAS            | FINGERPRINT  | PUBLIC |            DESCRIPTION             | ARCHITECTURE |      TYPE       |  SIZE   |         UPLOAD DATE          |
+----------------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
| alpine/edge/arm64 (1 more) | 8e0e9ef9adf6 | yes    | Alpine edge arm64 (20210102_13:09) | aarch64      | CONTAINER       | 4.10MB  | Jan 2, 2021 at 12:00am (UTC) |
+----------------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
| alpine/edge/arm64 (1 more) | 18c86dbf3c2d | yes    | Alpine edge arm64 (20210102_13:09) | aarch64      | VIRTUAL-MACHINE | 85.00MB | Jan 2, 2021 at 12:00am (UTC) |
+----------------------------+--------------+--------+------------------------------------+--------------+-----------------+---------+------------------------------+
```
```bash
$ lxc launch images:alpine/edge lxd-bastionx05 --config=user.user-data="$(cat ./lxd-bastionx-alpine.yaml)"
```
