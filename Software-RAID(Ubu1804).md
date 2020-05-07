# Software RAID

## はじめに

- 動作確認環境は Ubuntu18.04
  ```bash
  $ lsb_release -irc
  Distributor ID: Ubuntu
  Release:        18.04
  Codename:       bionic
  ```

## シナリオ

1. OS インストール時
   - OS インストール時にインストーラのウィザードから HDD 2台で RAID1 を構築
1. OS 再インストール時
   - OS 再インストール時に片側の HDD から `/home` 配下の引き継ぎたいファイルを救済
     - `/` と `/home` が別パーティションで既存 md をそのまま引き継いで `/home` をフォーマットせずに OS 再インストールするなら不要な手順
     - パーティションの切り方を変えたいとかの別の理由が無い限りは使用しない手順だが、手順を残す意味でのドキュメントの位置付け
     - 本手順と OS インストール後に Software RAID を構成する手順は、ほぼ同じとなる筈

## RAID1 構成例

- RAID1 なので Device は2個以上
- Patition
  - `/dev/md0` (/boot) 用として `/dev/vd{a,b}5`
  - `/dev/md1` (LVM) 用として `/dev/vd{a,b}7`
  - `swap` 用として別 Device に複数(`/dev/vd{a,b}6`)設定すると RAID0 の効果が有る
- Mount Point を `/boot` `/` `/home` に分けない場合は Multiple Device は1つ(md0 のみ)として読み替える  
![Software-RAID.configuration](./images/Operation-Manual/Ubuntu1804/Software-RAID.configuration.drawio.png)

## OS インストール時

- ディスクのパーティショニング  
**手動** を選択する。  
![OS-Install.Partition-Manual](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.Partition-Manual.png)  
2本の Disk のパーティションを同じ容量に切った後に **Configure softwate RAID** を選択する。  
※例では仮想ディスクなので問題は無いが、物理ディスクの場合は故障後に入れ替えた HDD が誤差の範囲で小さい場合を考慮して末尾に 100MB 程度の未使用領域を残す事を推奨する。  
![OS-Install.Partition-Disks](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.Partition-Disks.png)  
- Multiple Device の作成  
`/dev/vda5` と `/dev/vdb5` を選択し `/dev/md0` を作成する。  
![OS-Install.create-md0](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.create-md0.png)  
`/dev/vda7` と `/dev/vdb7` を選択し `/dev/md1` を作成する。  
![OS-Install.create-md1](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.create-md1.png)  
- Mount Point(/boot)  
作成した `/dev/md0` を `/boot` として割り当てる。今時は `ext4` でも良い筈だが、例では念の為に `ext2` (任意) としている。  
![OS-Install.MountPoint-md0](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.MountPoint-md0.png)  
- Mount Point(LVM)  
作成した `/dev/md1` を LVM の物理ボリュームとして割り当てる。  
![OS-Install.MountPoint-md0](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.MountPoint-md1.png)  
**Configure the Logical Volume Manager** を選択し、 `/` と `/home` を割り当てる。  
![OS-Install.Configure-LVM](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.Configure-LVM.png)  
**Finish partitioning and write changes to disk** を選択する。  
![OS-Install.FinishPartitioning](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-Install.FinishPartitioning.png)  

## OS 再インストール時

### 引き継ぎたいファイル

本ドキュメントでは以下を **引き継ぎたいファイル** として作成します。  
実際に運用している環境ならば引き継ぎたいファイルは存在している筈なので、読み飛ばして下さい。  
※外部メディアへの退避は別途検討して下さい  
```bash
$ mkdir -p ~/Work/TakeOver/etc

$ sudo cp -ip /etc/mdadm/mdadm.conf ~/Work/TakeOver/etc/mdadm.conf.$(hostname -s)

$ cat /proc/mdstat | tee ~/Work/TakeOver/proc.mdstat.$(date +%Y%m%dT%H%M)
Personalities : [raid1] [linear] [multipath] [raid0] [raid6] [raid5] [raid4] [raid10]
md1 : active raid1 vda7[0] vdb7[1]
      15891456 blocks super 1.2 [2/2] [UU]

md0 : active raid1 vda5[0] vdb5[1]
      372736 blocks super 1.2 [2/2] [UU]

unused devices: <none>

$ lsblk | tee ~/Work/TakeOver/lsblk.$(date +%Y%m%dT%H%M)
NAME            MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINT
sr0              11:0    1  921M  0 rom
vda             252:0    0   16G  0 disk
├─vda1          252:1    0    1K  0 part
├─vda5          252:5    0  365M  0 part
│ └─md0           9:0    0  364M  0 raid1 /boot
├─vda6          252:6    0  487M  0 part  [SWAP]
└─vda7          252:7    0 15.2G  0 part
  └─md1           9:1    0 15.2G  0 raid1
    ├─vg00-lv00 253:0    0 14.3G  0 lvm   /
    └─vg00-lv01 253:1    0  868M  0 lvm   /home
vdb               252:16   0   16G  0 disk
├─vdb1          252:17   0    1K  0 part
├─vdb5          252:21   0  365M  0 part
│ └─md0           9:0    0  364M  0 raid1 /boot
├─vdb6          252:22   0  487M  0 part  [SWAP]
└─vdb7          252:23   0 15.2G  0 part
  └─md1           9:1    0 15.2G  0 raid1
    ├─vg00-lv00 253:0    0 14.3G  0 lvm   /
    └─vg00-lv01 253:1    0  868M  0 lvm   /home

$ ls -ln ~/Work/TakeOver/{,etc}
/home/ubuntu/Work/TakeOver/:
total 12
drwxr-xr-x 2    0    0 4096 Mar 28 19:53 etc
-rw-rw-r-- 1 1000 1000  972 Mar 28 19:54 lsblk.20200328T1954
-rw-rw-r-- 1 1000 1000  278 Mar 28 19:54 proc.mdstat.20200328T1954

/home/ubuntu/Work/TakeOver/etc:
total 4
-rw-r--r-- 1 0 0 862 Mar 27 15:15 mdadm.conf.ubu18x02
```

### OS 再インストール前作業

#### RAIDメタデータの削除

- Ubuntu インストールメディアから起動し **Rescue a broken system** を選択  
![Rescue-a-broken-system](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Rescue-a-broken-system.png)
- 使用するファイルシステムは **Do not use a root file system** を選択  
![Do-not-use-a-root-file-system](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Do-not-use-a-root-file-system.png)
- Rescue mode の **Execute a shell in the installer enviroment** を選択  
![Execute-a-shell-in-the-installer-enviroment](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Execute-a-shell-in-the-installer-enviroment.png)
- **Continue** を選択すると Shell が立ち上がる  
![No-file-Executeing-a-shell.png](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.No-file-Executeing-a-shell.png)
- 起動した Shell で以下のコマンドを実行  
![Rescue-mode-Shell](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Rescue-mode-Shell.png)
  - LVM の停止  
  LVM を停止せずに RAID アレイを停止しようとすると `mdadm: Cannot get exclusive access to /dev/md<num>:Perhaps a running process, mounted filesystem or active volume group?` と使用中であるエラーメッセージが表示される。
    ```bash
    # lvscan
    # lvchange --available n /dev/vg00/lv00
    # lvchange --available n /dev/vg00/lv01
    ```
  - RAID アレイの停止  
  Rescue mode 中は md デバイス名が再インストール前と変わるので `/proc/mdstat` を確認後に実施すること。
    ```bash
    # cat /proc/mdstat
    # mdadm --misc --stop /dev/md127
    # mdadm --misc --stop /dev/md126
    ```
  - RAID メタデータの削除  
  デバイス名(/dev/vd[ab])は再インストール前と変わらない筈だが  `/proc/mdstat` を確認後に実施すること。
    ```bash
    # mdadm --zero-superblock /dev/vd[ab]5
    # mdadm --zero-superblock /dev/vd[ab]7
    ```
  - VG(Volume Group)名の変更(オプション)
    OS 再インストール時に指定する VG 名と `/dev/vdb` に残す VG 名が重複する場合は変更しておく。
    ```bash
    # mdadm --create /dev/md125 --verbose --level=1 --raid-devices=2 /dev/vdb7 missing
    mdadm: Note: this array has metadata at the start and
        may not be suitable as a boot device.  If you plan to
        store '/boot' on this device please ensure that
        your boot-loader understands md/v1.x metadata, or use
        --metadata=0.90
    mdadm: size set to 15891456K
    mdadm: automatically enabling write-intent bitmap on large array
    Continue creating array? y
    mdadm: Defaulting to version 1.2 metadata
    mdadm: array /dev/md125 started.
    ```
    ```bash
    # vgscan
      Reading all physical volumes.  This may take a while...
      Found volume group "vg00" using metadata type lvm2
    
    # vgrename vg00 vg00vdb
      Volume group "vg00" successfully renamed to "vg00vdb"
    
    # vgdisplay -C
      VG       #PV #LV #SN Attr   VSize   VFree
      vg00vdb    1   2   0 wz--n- 15.15g     0
  
    # lvscan
      inacctive          '/dev/vg00vdb/lv00'  [14.30 GiB] inherit
      inacctive          '/dev/vg00vdb/lv01'  [868.00 MiB] inherit
    ```
    ```bash
    # cat /proc/mdstat
    # mdadm --misc --stop /dev/md125
    ```
    ```bash
    # cat /proc/mdstat
    # mdadm --zero-superblock /dev/vdb7
    ```
- reboot
  ```bash
  # shutdown -r now
  ```

### OS 再インストールの実施

#### 概要
- 片側の Disk(/dev/vda) のみを指定して再インストールを実施する
- もう一方の Disk(/dev/vdb) は **引き継ぎたいファイル** が保存されている事になるので再インストール時には指定しない

#### OS 再インストール

- 必要に応じて Rescue mode にて起動後に片側の Disk(/dev/vda)のパーティション設定を `fdisk` コマンド等で実施すること
- **Manual** を選択する  
![OS-ReInstall.Partition-Manual](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Manual.png)
- 片側の Disk(/dev/vda5)を `/boot` として指定  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-vda5.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-vda5-boot.png)  
- 片側の Disk(/dev/vda7)を LVM の `PV` として指定  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-vda7.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-vda7-lvm.png)  
- **Configure the Logical Volume Manager** を選択  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Configure-the-LVM.png)  
- **VG** を作成  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Create-VG.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-VG-Name.png)  
- `PV` として指定した片側の Disk(/dev/vda7)を選択  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Select-PV.png)  
- **LV(/)** を作成  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Create-LV00.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV00.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-LV-Name-LV00.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-LV-Size-LV00.png)  
- **LV(/home)** を作成  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Create-LV01.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV01.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-LV-Name-LV01.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-LV-Size-LV01.png)  
- **LV** の確定  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-LVM-Configration-Finish.png)  
- **File System(/)** を作成  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV00-root.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Setup-VG00-LV00-root.png)  
- **File System(/home)** を作成  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV01-home.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Setup-VG00-LV01-home.png)  
- **File System** の確定  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Finish-and-Write.png)  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Partition-Finish-and-Write-Continue.png)  
- **GRUB** インストール  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Install-the-GRUB.png)  
- `/dev/vda` を選択する  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Install-the-GRUB-vda.png)  
- **OS 再インストール** の終了確認  
![](./images/Operation-Manual/Ubuntu1804/Software-RAID.OS-ReInstall.Finish-the-Instllation.png)  

### OS 再インストール後作業

- 状態確認
  ```bash
  $ df -h
  Filesystem             Size  Used Avail Use% Mounted on
  udev                   966M     0  966M   0% /dev
  tmpfs                  200M  712K  199M   1% /run
  /dev/mapper/vg00-lv00   14G  1.8G   12G  14% /
  tmpfs                  997M     0  997M   0% /dev/shm
  tmpfs                  5.0M     0  5.0M   0% /run/lock
  tmpfs                  997M     0  997M   0% /sys/fs/cgroup
  /dev/mapper/vg00-lv01  937M  2.4M  870M   1% /home
  /dev/vda5              477M   77M  371M  18% /boot
  tmpfs                  200M     0  200M   0% /run/user/1000
  
  $ swapon -s
  Filename                                Type            Size    Used    Priority
  /dev/vdb6                               partition       511996  0       -2
  /dev/vda6                               partition       511996  0       -3
  
  $ lsblk | grep -v ^loop
  NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
  sr0              11:0    1 1024M  0 rom  
  vda             252:0    0   16G  0 disk 
  ├─vda1        252:1    0    1K  0 part 
  ├─vda5        252:5    0  500M  0 part /boot
  ├─vda6        252:6    0  500M  0 part [SWAP]
  └─vda7        252:7    0 14.9G  0 part 
    ├─vg00-lv00 253:0    0   14G  0 lvm  /
    └─vg00-lv01 253:1    0  940M  0 lvm  /home
  vdb             252:16   0   16G  0 disk 
  ├─vdb1        252:17   0    1K  0 part 
  ├─vdb5        252:21   0  500M  0 part 
  ├─vdb6        252:22   0  500M  0 part [SWAP]
  └─vdb7        252:23   0 14.9G  0 part
  
  $ cat /proc/mdstat
  Personalities : [linear] [multipath] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10]
  unused devices: <none>
  ```
- 引き継ぎたいファイルが存在していないこと
  ```bash
  $ ls -l ~/Work/TakeOver
  ls: cannot access '/home/ubuntu/Work/TakeOver': No such file or directory
  ```

#### 引き継ぎたいファイルの退避

##### 引き継ぎたいファイルの退避【cp コマンド】

旧ディスク(`/dev/vdb`)上に保存されている **引き継ぎたいファイル** を新ディスク(`/dev/vda`)へ退避します。  
- 旧ディスクのみで縮退構成の RAID1 デバイスを作成
  ```bash
  $ sudo fdisk -l /dev/vdb
  Disk /dev/vdb: 16 GiB, 17179869184 bytes, 33554432 sectors
  Units: sectors of 1 * 512 = 512 bytes
  Sector size (logical/physical): 512 bytes / 512 bytes
  I/O size (minimum/optimal): 512 bytes / 512 bytes
  Disklabel type: dos
  Disk identifier: 0xa0cf96bd
  
  Device     Boot   Start      End  Sectors  Size Id Type
  /dev/vdb1          2046 33552383 33550338   16G  5 Extended
  /dev/vdb5  *       2048   749567   747520  365M fd Linux raid autodetect
  /dev/vdb6        751616  1748991   997376  487M 82 Linux swap / Solaris
  /dev/vdb7       1751040 33552383 31801344 15.2G fd Linux raid autodetect
  
  $ sudo mdadm --create /dev/md125 --verbose --level=1 --raid-devices=2 /dev/vdb7 missing
  mdadm: Note: this array has metadata at the start and
      may not be suitable as a boot device.  If you plan to
      store '/boot' on this device please ensure that
      your boot-loader understands md/v1.x metadata, or use
      --metadata=0.90
  mdadm: size set to 15891456K
  Continue creating array? y
  mdadm: Defaulting to version 1.2 metadata
  mdadm: array /dev/md125 started.

  $ cat /proc/mdstat 
  Personalities : [linear] [multipath] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10] 
  md125 : active raid1 vdb7[0]
        15891456 blocks super 1.2 [2/1] [U_]
        
  unused devices: <none>
  ```
- 旧ディスク上の LV を有効化
  ```bash
  $ sudo vgscan
    Reading volume groups from cache.
    Found volume group "vg00vdb" using metadata type lvm2
    Found volume group "vg00" using metadata type lvm2
  
  $ sudo vgdisplay -C
    VG      #PV #LV #SN Attr   VSize  VFree
    vg00      1   2   0 wz--n- <14.95g    0
    vg00vdb   1   2   0 wz--n-  15.15g    0

  $ sudo lvscan
    ACTIVE            '/dev/vg00vdb/lv00' [14.30 GiB] inherit
    ACTIVE            '/dev/vg00vdb/lv01' [868.00 MiB] inherit
    ACTIVE            '/dev/vg00/lv00' [<14.18 GiB] inherit
    ACTIVE            '/dev/vg00/lv01' [784.00 MiB] inherit
  ```
- 旧ディスクをマウント
  ```bash
  $ sudo mount /dev/vg00vdb/lv00 /mnt
  $ sudo mount /dev/vg00vdb/lv01 /mnt/home
  ```
- 引き継ぎたいファイルの確認
  ```bash
  $ ls -ln /mnt/home/ubuntu/Work/TakeOver/{,etc/}
  /mnt/home/ubuntu/Work/TakeOver/:
  total 12
  drwxr-xr-x 2    0    0 4096 Mar 28 19:53 etc
  -rw-rw-r-- 1 1000 1000  972 Mar 28 19:54 lsblk.20200328T1954
  -rw-rw-r-- 1 1000 1000  278 Mar 28 19:54 proc.mdstat.20200328T1954
  
  /mnt/home/ubuntu/Work/TakeOver/etc/:
  total 4
  -rw-r--r-- 1 0 0 862 Mar 27 15:15 mdadm.conf.ubu18x02
  ```
- 新ディスク(`/dev/vda`)へ引き継ぎたいファイルを退避
  ```bash
  $ sudo cp -ipR /mnt/home/ubuntu/Work ~/
  ```

##### 引き継ぎたいファイルの退避【パーティション単位】

recovery mode で起動し `dump / restore` コマンドからパーティション単位でファイルの退避を実施する。  
- `dump / restore` コマンドのインストール
  ```bash
  $ apt-cache policy dump
  $ sudo apt-get update
  $ sudo apt-get install --no-install-recommends dump
  $ sudo shutdown -r now
  ```
- **Advanced options for Ubuntu** を選択
  ```
                         GNU GRUB  version 2.02
   +--------------------------------------------------------------------------+
   | Ubuntu                                                                   | 
   |*Advanced options for Ubuntu                                              |
   |                                                                          | 
   +--------------------------------------------------------------------------+
  ```
- **recovery mode** を選択
  ```
                         GNU GRUB  version 2.02
   +--------------------------------------------------------------------------+
   | Ubuntu, with Linux 4.15.0-76-generic                                     | 
   |*Ubuntu, with Linux 4.15.0-76-generic (recovery mode)                     |
   |                                                                          |
   +--------------------------------------------------------------------------+
  ```
- **root(Drop to root shell prompt)** を選択
  ```
       ┌──────────────────────────────────┐
       │ Recovery Menu (filesystem state: read-only)                        │
       │                                                                    │
       │            resume            Resume normal boot                    │
       │            clean             Try to make free space                │
       │            dpkg              Repair broken packages                │
       │            fsck              Check all file systems                │
       │            grub              Update grub bootloader                │
       │            network           Enable networking                     │
       │            root              Drop to root shell prompt             │
       │            system-summary    System summary                        │
       │                                                                    │
       │                                                                    │
       │                                                                    │
       │                                                                    │
       │                               <Ok>                                 │
       │                                                                    │
       └──────────────────────────────────┘
  ```
- [Return] キーを押下する
  ```bash
  Press Enter for maintenance
  (or press Control-D to continue): 
  root@ubu18x02:~# 
  ```
- 新ディスク(`/home`) の確認
  ```bash
  # which dump restore
  /sbin/dump
  /sbin/restore
  # df -h /home
  Filesystem             Size  Used Avail Use% Mounted on
  /dev/mapper/vg00-lv01  756M  2.8M  699M   1% /home
  # mount | grep /home
  /dev/mapper/vg00-lv01 on /home type ext4 (rw,relatime,data=ordered)
  # umount /home
  ```
- `restore` 先パーティション(新ディスク)の準備  
`mkfs` コマンドを使用するので、新ディスクの内容は破棄される。
  ```bash
  # mkfs.ext4 /dev/vg00/lv01
  mke2fs 1.44.1 (24-Mar-2018)
  /dev/vg00/lv01 contains a ext4 file system
          last mounted on /home on Tue Mar 31 17:37:56 2020
  Proceed anyway? (y,N) y
  Creating filesystem with 200704 4k blocks and 50176 inodes
  Filesystem UUID: 4ed9bcd6-9581-43ac-9308-b9c6e36057b3
  Superblock backups stored on blocks: 
          32768, 98304, 163840
  
  Allocating group tables: done                            
  Writing inode tables: done                            
  Creating journal (4096 blocks): done
  Writing superblocks and filesystem accounting information: done
  ```
- `dump` 元パーティション(旧ディスク)と `restore` 先パーティション(新ディスク)をマウント
  ```bash
  # mkdir /mnt/{old,new}-patition
  # mount /dev/vg00vdb/lv01 /mnt/old-patition
  # mount /dev/vg00/lv01 /mnt/new-patition
  # mount | grep -E "(old|new)"-patition
  /dev/mapper/vg00vdb-lv01 on /mnt/old-patition type ext4 (rw,relatime,data=ordered)
  /dev/mapper/vg00-lv01 on /mnt/new-patition type ext4 (rw,relatime,data=ordered)
  ```
- `restore` 先パーティション(新ディスク)へ移動
  ```bash
  # cd /mnt/new-patition
  # ls -l
  total 16
  drwx------ 2 root root 16384 Mar 31 17:41 lost+found
  # rmdir ./lost+found
  ```
- `dump / restore` コマンドの実施
  ```bash
  # /sbin/dump -0q -b 512 -f - /mnt/old-patition | /sbin/restore -r -b 512 -f -
  DUMP: Date of this level 0 dump: Tue Mar 31 18:07:00 2020
  DUMP: Dumping /dev/mapper/vg00vdb-lv01 (/mnt/old-patition) to standard output
  DUMP: Label: none
  DUMP: Writing 512 Kilobyte records
  DUMP: mapping (Pass I) [regular files]
  DUMP: mapping (Pass II) [directories]
  DUMP: estimated 1776 blocks.
  DUMP: Volume 1 started with block 1 at: Tue Mar 31 18:07:00 2020
  DUMP: dumping (Pass III) [directories]
  DUMP: dumping (Pass IV) [regular files]
  DUMP: 28.83% done, finished in 0:00
  DUMP: Volume 1 completed at: Tue Mar 31 18:07:00 2020
  DUMP: Volume 1 1536 blocks (1.50MB)
  DUMP: 1536 blocks (1.50MB)
  DUMP: finished in less than a second
  DUMP: Date of this level 0 dump: Tue Mar 31 18:07:00 2020
  DUMP: Date this dump completed:  Tue Mar 31 18:07:00 2020
  DUMP: Average transfer rate: 0 kB/s
  DUMP: DUMP IS DONE
  ```
- `restoresymtable` ファイルの削除
  ```bash
  # ls -l
  total 104
  drwx------ 2 root   root    4096 Apr  8  2019 lost+found
  -rw------- 1 root   root   95112 Mar 31 18:07 restoresymtable
  drwxr-xr-x 6 ubuntu ubuntu  4096 Mar 29 18:16 ubuntu
  # rm ./restoresymtable
  ```
- recovery mode から離脱
  ```bash
  # cd
  # umount /mnt/old-patition
  # umount /mnt/new-patition
  # rmdir /mnt/{old,new}-patition
  # shutdown -r now
  ```

#### 旧ディスクのパーティション

旧ディスク => 新ディスクへのファイルの退避後に実施します。  
※本章を実施すると旧ディスクの内容は消去されます  
- LV の停止
  ```bash
  $ sudo lvscan
    ACTIVE            '/dev/vg00vdb/lv00' [14.30 GiB] inherit
    ACTIVE            '/dev/vg00vdb/lv01' [868.00 MiB] inherit
    ACTIVE            '/dev/vg00/lv00' [<14.18 GiB] inherit
    ACTIVE            '/dev/vg00/lv01' [784.00 MiB] inherit
  
  $ sudo lvchange --available n /dev/vg00vdb/lv00
  $ sudo lvchange --available n /dev/vg00vdb/lv01
  
  $ sudo lvscan 
    inactive          '/dev/vg00vdb/lv00' [14.30 GiB] inherit
    inactive          '/dev/vg00vdb/lv01' [868.00 MiB] inherit
    ACTIVE            '/dev/vg00/lv00' [<14.18 GiB] inherit
    ACTIVE            '/dev/vg00/lv01' [784.00 MiB] inherit
  ```
- RAID アレイの停止
  ```bash
  $ cat /proc/mdstat
  $ sudo mdadm --misc --stop /dev/md127
  ```
- RAID メタデータの削除
  ```bash
  $ sudo mdadm --zero-superblock /dev/vdb7
  ```
- 新ディスクのパーティション情報を表示  
表示された `Sectors` から `1` 引いた値を旧ディスクのパーティション作成で指定する。
  ```bash
  $ sudo fdisk -l /dev/vda
  Disk /dev/vda: 16 GiB, 17179869184 bytes, 33554432 sectors
  Units: sectors of 1 * 512 = 512 bytes
  Sector size (logical/physical): 512 bytes / 512 bytes
  I/O size (minimum/optimal): 512 bytes / 512 bytes
  Disklabel type: dos
  Disk identifier: 0x59522a54
  
  Device     Boot   Start      End  Sectors  Size Id Type
  /dev/vda1          4094 33349630 33345537 15.9G  5 Extended
  /dev/vda5  *       4096  1028095  1024000  500M 83 Linux
  /dev/vda6       1030144  2054143  1024000  500M 82 Linux swap / Solaris
  /dev/vda7       2056192 33349630 31293439 14.9G 8e Linux LVM
  ```
- 旧ディスクのパーティションを同様に切り直す  
  既存パーティションを削除します。
  ```bash
  $ sudo fdisk /dev/vdb
  Command (m for help): d
  Partition number (1,5-7, default 7): 

  Command (m for help): d
  Partition number (1,5,6, default 6): 

  Command (m for help): d
  Partition number (1,5, default 5): 

  Command (m for help): d
  Selected partition 1
  Partition 1 has been deleted.
  ```
  拡張パーティションを作成します。  
  ```bash
  Command (m for help): n
  Partition type
     p   primary (0 primary, 0 extended, 4 free)
     e   extended (container for logical partitions)
  Select (default p): e
  Partition number (1-4, default 1): 1
  First sector (2048-33554431, default 2048): 
  Last sector, +sectors or +size{K,M,G,T,P} (2048-33554431, default 33554431): +33345536
  
  Created a new partition 1 of type 'Extended' and of size 15.9 GiB.
  ```
  `/boot` 用に論理パーティションを作成します。
  ```bash
  Command (m for help): n
  Partition type
     p   primary (0 primary, 1 extended, 3 free)
     l   logical (numbered from 5)
  Select (default p): l
  
  Adding logical partition 5
  First sector (4096-33349630, default 4096): 
  Last sector, +sectors or +size{K,M,G,T,P} (4096-33349630, default 33349630): +1023999
  
  Created a new partition 5 of type 'Linux' and of size 500 MiB.
  ```
  `swap` 用に論理パーティションを作成します。
  ```bash
  Command (m for help): n
  Partition type
     p   primary (0 primary, 1 extended, 3 free)
     l   logical (numbered from 5)
  Select (default p): l
  
  Adding logical partition 6
  First sector (1030144-33349630, default 1030144): 
  Last sector, +sectors or +size{K,M,G,T,P} (1030144-33349630, default 33349630): +1023999
  
  Created a new partition 6 of type 'Linux' and of size 500 MiB.
  ```
  `LVM PV` 用に論理パーティションを作成します。
  ```bash
  Command (m for help): n
  Partition type
     p   primary (0 primary, 1 extended, 3 free)
     l   logical (numbered from 5)
  Select (default p): l
  
  Adding logical partition 7
  First sector (2056192-33349630, default 2056192): 
  Last sector, +sectors or +size{K,M,G,T,P} (2056192-33349630, default 33349630): 
  
  Created a new partition 7 of type 'Linux' and of size 14.9 GiB.
  ```
  `/boot` 用パーティションのタイプを `Linux raid autodetect(fd)` に設定します。
  ```bash
  Command (m for help): t
  Partition number (1,5-7, default 7): 5
  Hex code (type L to list all codes): fd
  
  Changed type of partition 'Linux' to 'Linux raid autodetect'.
  ```
  `swap` 用パーティションのタイプを `Linux swap(82)` に設定します。
  ```bash
  Command (m for help): t
  Partition number (1,5-7, default 7): 6
  Hex code (type L to list all codes): 82
  
  Changed type of partition 'Linux' to 'Linux swap / Solaris'.
  ```
  `LVM PV` 用パーティションのタイプを `Linux raid autodetect(fd)` に設定します。
  ```bash
  Command (m for help): t
  Partition number (1,5-7, default 7): 7
  Hex code (type L to list all codes): fd Linux raid autodetect
  
  Changed type of partition 'Linux' to 'Linux raid autodetect'.
  ```
  `/boot` 用パーティションにブートフラグを立てます。
  ```bash
  Command (m for help): a
  Partition number (1,5-7, default 7): 5
  ```
  設定を確認します。
  ```bash
  Command (m for help): p
  Disk /dev/vdb: 16 GiB, 17179869184 bytes, 33554432 sectors
  Units: sectors of 1 * 512 = 512 bytes
  Sector size (logical/physical): 512 bytes / 512 bytes
  I/O size (minimum/optimal): 512 bytes / 512 bytes
  Disklabel type: dos
  Disk identifier: 0xa0cf96bd
  
  Device     Boot   Start      End  Sectors  Size Id Type
  /dev/vdb1          2048 33349630 33347583 15.9G  5 Extended
  /dev/vdb5  *       4096  1028095  1024000  500M fd Linux raid autodetect
  /dev/vdb6       1030144  2054143  1024000  500M 82 Linux swap / Solaris
  /dev/vdb7       2056192 33349630 31293439 14.9G fd Linux raid autodetect
  ```
  パーティション情報を書き込みます。
  ```bash
  Command (m for help): w
  The partition table has been altered.
  Calling ioctl() to re-read partition table.
  Syncing disks.
  ```

#### 旧ディスクの Multiple Devices 化

- 旧ディスクのみで縮退構成の RAID1 デバイスを作成  
  `/boot` 用と `LVM PV` 用の MD デバイスを作成します。  
  ```bash
  $ sudo mdadm --create /dev/md0 \
  > --verbose --level=1 --raid-devices=2 /dev/vdb5 missing
  (..snip..)
  mdadm: size set to 510976K
  Continue creating array? Y
  mdadm: Defaulting to version 1.2 metadata
  mdadm: array /dev/md0 started.
  $ sudo mdadm --create /dev/md1 \
  > --verbose --level=1 --raid-devices=2 /dev/vdb7 missing
  (..snip..)
  mdadm: size set to 15637440K
  Continue creating array? Y
  mdadm: Defaulting to version 1.2 metadata
  mdadm: array /dev/md1 started.
  ```
  MD デバイスが1本のディスク(`[2/1] [_U]`)で構成されている事を確認します。
  ```bash
  $ cat /proc/mdstat
  Personalities : [linear] [multipath] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10] 
  md1 : active raid1 vdb7[1]
        15637440 blocks super 1.2 [2/1] [_U]
        
  md0 : active raid1 vdb5[1]
        510976 blocks super 1.2 [2/1] [_U]
        
  unused devices: <none>
  ```
  MD デバイスが旧ディスク(`/dev/vdb`)側で作成されている事を確認します。
  ```bash
  $ lsblk 
  NAME          MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINT
  sr0              11:0    1  921M  0 rom
  vda             252:0    0   16G  0 disk
  ├─vda1        252:1    0    1K  0 part
  ├─vda5        252:5    0  500M  0 part  /boot
  ├─vda6        252:6    0  500M  0 part  [SWAP]
  └─vda7        252:7    0 14.9G  0 part
    ├─vg00-lv00 253:0    0   14G  0 lvm   /
    └─vg00-lv01 253:1    0  968M  0 lvm   /home
  vdb             252:16   0   16G  0 disk
  ├─vdb1        252:17   0    1K  0 part
  ├─vdb5        252:21   0  500M  0 part
  │ └─md0        9:0    0  499M  0 raid1        # <= 
  ├─vdb6        252:22   0  500M  0 part  [SWAP]
  └─vdb7        252:23   0 14.9G  0 part
    └─md1         9:1    0 14.9G  0 raid1        # <=
  ```
  ```bash
  $ grep kernel: /var/log/syslog | grep " md"
  Mar 31 22:55:16 ubu18x02 kernel: [ 2047.033078] md/raid1:md0: active with 1 out of 2 mirrors
  Mar 31 22:55:16 ubu18x02 kernel: [ 2047.033114] md0: detected capacity change from 0 to 523239424
  Mar 31 22:56:05 ubu18x02 kernel: [ 2096.703301] md/raid1:md1: active with 1 out of 2 mirrors
  Mar 31 22:56:05 ubu18x02 kernel: [ 2096.703331] md1: detected capacity change from 0 to 16012738560
  ```
  ```bash
  $ sudo cp -ip /etc/mdadm/mdadm.conf{,_20200331T2146.orig}
  $ echo -e "\n# definitions of existing MD arrays\n" | sudo tee -a /etc/mdadm/mdadm.conf
  $ sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
  ARRAY /dev/md0 metadata=1.2 name=ubu18x02:0 UUID=5f7defa9:1d310e19:887a26a6:d32f4f4b
  ARRAY /dev/md1 metadata=1.2 name=ubu18x02:1 UUID=8d4aa672:675ea6da:fdf98b91:9693e8cc
  $ grep -E md"(0|1)" /etc/mdadm/mdadm.conf
  ARRAY /dev/md0 metadata=1.2 name=ubu18x02:0 UUID=5f7defa9:1d310e19:887a26a6:d32f4f4b
  ARRAY /dev/md1 metadata=1.2 name=ubu18x02:1 UUID=8d4aa672:675ea6da:fdf98b91:9693e8cc
  ```

#### 縮退構成の RAID1 デバイスへファイルをコピー

##### '/boot' パーティション

- ファイルシステムの作成
  ```bash
  $ sudo mkfs.ext4 /dev/md0
  mke2fs 1.44.1 (24-Mar-2018)
  Creating filesystem with 510976 1k blocks and 128016 inodes
  Filesystem UUID: ad741fe0-6893-4d96-823f-ee2af7dbb0ed
  Superblock backups stored on blocks: 
          8193, 24577, 40961, 57345, 73729, 204801, 221185, 401409
  
  Allocating group tables: done                            
  Writing inode tables: done                            
  Creating journal (8192 blocks): done
  Writing superblocks and filesystem accounting information: done
  ```
- 現用 `/boot` からファイルをコピー
  ```bash
  $ sudo mount /dev/md0 /mnt
  $ cd /mnt
  $ ls -l
  total 12
  drwx------ 2 root root 12288 Mar 31 23:11 lost+found
  $ sudo rmdir ./lost+found
  $ sudo /sbin/dump -0q -b 512 -f - /boot | \
  > sudo /sbin/restore -r -b 512 -f -
    DUMP: Date of this level 0 dump: Tue Mar 31 23:20:57 2020
    DUMP: Dumping /dev/vda5 (/boot) to standard output
    DUMP: Label: none
    DUMP: Writing 512 Kilobyte records
    DUMP: mapping (Pass I) [regular files]
    DUMP: mapping (Pass II) [directories]
    DUMP: estimated 77075 blocks.
    DUMP: Volume 1 started with block 1 at: Tue Mar 31 23:20:58 2020
    DUMP: dumping (Pass III) [directories]
    DUMP: dumping (Pass IV) [regular files]
    DUMP: 0.66% done, finished in 0:00
    DUMP: Volume 1 completed at: Tue Mar 31 23:20:59 2020
    DUMP: Volume 1 76800 blocks (75.00MB)
    DUMP: Volume 1 took 0:00:01
    DUMP: Volume 1 transfer rate: 76800 kB/s
    DUMP: 76800 blocks (75.00MB)
    DUMP: finished in 1 seconds, throughput 76800 kBytes/sec
    DUMP: Date of this level 0 dump: Tue Mar 31 23:20:57 2020
    DUMP: Date this dump completed:  Tue Mar 31 23:20:59 2020
    DUMP: Average transfer rate: 76800 kB/s
    DUMP: DUMP IS DONE
  ```
  ```bash
  $ sudo rm ./restoresymtable
  $ df -h /boot /mnt
  Filesystem      Size  Used Avail Use% Mounted on
  /dev/vda5       477M   77M  371M  18% /boot
  /dev/md0        476M   77M  370M  18% /mnt
  ```
- 新 `/boot` へ移行
  ```bash
  $ cd
  $ sudo umount /boot /mnt
  $ sudo mount /dev/md0 /boot
  $ df -h /boot
  Filesystem      Size  Used Avail Use% Mounted on
  /dev/md0        476M   77M  370M  18% /boot
  $ mount | grep boot
  /dev/md0 on /boot type ext4 (rw,relatime,data=ordered)
  ```
  ```bash
  $ sudo cp -ip /etc/fstab ~/Work/config/etc/fstab_20200331T2133.orig
  $ ls -l /dev/disk/by-uuid/ | grep -E "(vda5|md0)"
  lrwxrwxrwx 1 root root 10 Mar 31 22:21 166f8d0f-0618-4347-b68f-997e6c4a4cdf -> ../../vda5
  lrwxrwxrwx 1 root root  9 Mar 31 23:11 ad741fe0-6893-4d96-823f-ee2af7dbb0ed -> ../../md0
  $ grep -E "(vda5|166f8d0f-0618-4347-b68f-997e6c4a4cdf)" /etc/fstab
  # /boot was on /dev/vda5 during installation
  UUID=166f8d0f-0618-4347-b68f-997e6c4a4cdf /boot           ext4    defaults        0       2
  $ sudo sed -i 's/vda5/md0/' /etc/fstab
  $ sudo sed -i 's/166f8d0f-0618-4347-b68f-997e6c4a4cdf/ad741fe0-6893-4d96-823f-ee2af7dbb0ed/' /etc/fstab
  $ diff -us ~/Work/config/etc/fstab_20200331T2133.orig /etc/fstab
   # <file system> <mount point>   <type>  <options>       <dump>  <pass>
   /dev/mapper/vg00-lv00 /               ext4    errors=remount-ro 0       1
  -# /boot was on /dev/vda5 during installation
  -UUID=166f8d0f-0618-4347-b68f-997e6c4a4cdf /boot           ext4    defaults        0       2
  +# /boot was on /dev/md0 during installation
  +UUID=ad741fe0-6893-4d96-823f-ee2af7dbb0ed /boot           ext4    defaults        0       2
   /dev/mapper/vg00-lv01 /home           ext4    defaults        0       2
  ```
  ```bash
  $ sudo umount /boot
  $ df -h /boot
  Filesystem             Size  Used Avail Use% Mounted on
  /dev/mapper/vg00-lv00   14G  5.5G  7.6G  43% /
  $ sudo mount /boot
  $ df -h /boot
  Filesystem      Size  Used Avail Use% Mounted on
  /dev/md0        476M   77M  370M  18% /boot
  ```
- 新 `/boot` 側 Disk へブートローダーをインストール
  ```bash
  $ sudo grub-install --verbose --boot-directory=/boot /dev/vdb
  grub-install: info: executing modprobe efivars 2>/dev/null.
  grub-install: info: Looking for /sys/firmware/efi ...
  grub-install: info: ... not found. Looking for /proc/device-tree ...
  grub-install: info: ... not found.
  Installing for i386-pc platform.
  grub-install: info: cannot open `/boot/grub/device.map': No such file or directory.
  grub-install: info: copying `/usr/lib/grub/i386-pc/part_sun.mod' -> `/boot/grub/i386-pc/part_sun.mod'.
  grub-install: info: copying `/usr/lib/grub/i386-pc/vga_text.mod' -> `/boot/grub/i386-pc/vga_text.mod'.
  (..snip..)
  grub-install: info: saving <121,0,512>.
  grub-install: info: saving <122,0,512>.
  Installation finished. No error reported.
  ```
- unsigned kernel image のインストール
  BIOS(not EFI)環境 + Signed kernel image の組み合わせで md127 問題が発生する場合に実施する。  
  なお、このタイミングで unsigned kernel image のインストールを実施した場合 `update-initramfs` コマンドの実施は不要である。
  ```bash
  $ apt-cache search $(uname -r)
  $ dpkg -l | grep $(uname -r)
  $ sudo apt-get install linux-image-unsigned-5.4.0-29-generic
  $ dpkg -l | grep linux-
  $ dpkg -l > ~/Work/logs/dpkg-l_$(hostname -s)_$(date +%Y%m%dT%H%M).out
  ```
- 新 `/boot` 用 `initrd.img` の作成
  ```bash
  $ ls -l /etc/initramfs-tools/conf.d/resume
  ls: cannot access '/etc/initramfs-tools/conf.d/resume': No such file or directory
  $ echo RESUME=$(blkid | grep TYPE=\"swap\" | head -n 1 | awk '{print $2}' | sed 's/\"//g') | \
  > sudo tee /etc/initramfs-tools/conf.d/resume
  RESUME=UUID=69052cd4-0656-4b9e-a738-966ad5318d7d
  ```
  ```bash
  $ ls -l /boot/initrd.img-$(uname -r)
  -rw-r--r-- 1 root root 58193988 Mar 31 21:56 /boot/initrd.img-4.15.0-76-generic
  $ sudo update-initramfs -u -k 'all'
  update-initramfs: Generating /boot/initrd.img-4.15.0-76-generic
  $ ls -l /boot/initrd.img-$(uname -r)
  -rw-r--r-- 1 root root 58195877 Mar 31 23:54 /boot/initrd.img-4.15.0-76-generic
  ```
- 再起動
  ```bash
  $ sudo sync
  $ sudo shutdown -r now
  ```
- 新 `/boot` から起動  
**BIOS** レベルで新 `/boot` 側 Disk(/dev/md = /dev/vdb) から起動する様に設定する。旧 `/boot` 側 Disk(`/dev/vda`) から起動すると `update-initramfs` が効いていないので md127 問題が発生する。  
※**libvirt** なら `F12` 押下で一時的に変更出来る  
- 起動後の確認
  ```bash
  $ cat /proc/mdstat 
  Personalities : [raid1] [linear] [multipath] [raid0] [raid6] [raid5] [raid4] [raid10] 
  md1 : active raid1 vdb7[0]
        15637440 blocks super 1.2 [2/1] [U_]
        
  md0 : active raid1 vdb5[0]
        510976 blocks super 1.2 [2/1] [U_]
        
  unused devices: <none>
  ```
  ```bash
  $ ls -l /dev/md?
  brw-rw---- 1 root disk 9, 0 Apr  1 02:48 /dev/md0
  brw-rw---- 1 root disk 9, 1 Apr  1 02:48 /dev/md1
  ```

##### '/' と '/home' パーティション

- LVM の確認
  ```bash
  $ sudo pvdisplay -C
    PV         VG   Fmt  Attr PSize   PFree
    /dev/vda7  vg00 lvm2 a--  <14.92g 8.00m
  $ sudo vgdisplay -C
    VG   #PV #LV #SN Attr   VSize   VFree
    vg00   1   2   0 wz--n- <14.92g 8.00m
  $ sudo lvdisplay -C
    LV   VG   Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
    lv00 vg00 -wi-ao----  13.97g
    lv01 vg00 -wi-ao---- 960.00m
  ```
- LV を新 Disk(/dev/vdb)へ移行
  ```bash
  $ sudo pvcreate /dev/md1
    Physical volume "/dev/md1" successfully created.
  $ sudo pvdisplay -C
    PV         VG   Fmt  Attr PSize   PFree 
    /dev/md1        lvm2 ---   14.91g 14.91g
    /dev/vda7  vg00 lvm2 a--  <14.92g  8.00m
  ```
  ```bash
  $ sudo vgextend vg00 /dev/md1
    Volume group "vg00" successfully extended
  $ sudo vgdisplay -C
    VG   #PV #LV #SN Attr   VSize   VFree 
    vg00   2   2   0 wz--n- <29.83g <14.92g
  ```
- PE の確認  
旧 Disk 側 `Allocated PE` と比較して、新 Disk 側 `Free PE` が同数以上であること。  
新 Disk 側が少なければ `resize2fs` と `lvreduce` で縮小する等を検討する。
  ```bash
  $ sudo pvdisplay | grep -E "(---|PV Name|PE)"
    --- Physical volume ---
    PV Name               /dev/vda7
    PE Size               4.00 MiB
    Total PE              3819
    Free PE               2
    Allocated PE          3817
    --- Physical volume ---
    PV Name               /dev/md1
    PE Size               4.00 MiB
    Total PE              3817
    Free PE               3817
    Allocated PE          0
  ```
  ```bash
  $ time sudo pvmove /dev/vda7 /dev/md1
    /dev/vda7: Moved: 0.00%
    /dev/vda7: Moved: 5.45%
    /dev/vda7: Moved: 10.61%
    (..snip..)
    /dev/vda7: Moved: 93.71%
    /dev/vda7: Moved: 98.53%
    /dev/vda7: Moved: 100.00%
  
  real    5m15.503s
  user    0m0.075s
  sys     0m0.085s
  ```
- PV の確認  
旧 Disk 側(`/dev/vda7`)が使用されていないこと。
  ```bash
  $ sudo pvdisplay -C
    PV         VG   Fmt  Attr PSize   PFree  
    /dev/md1   vg00 lvm2 a--   14.91g      0 
    /dev/vda7  vg00 lvm2 a--  <14.92g <14.92g
  
  $ sudo pvdisplay | grep -E "(---|PV Name|PE)"
    --- Physical volume ---
    PV Name               /dev/vda7
    PE Size               4.00 MiB
    Total PE              3819
    Free PE               3819
    Allocated PE          0        # <=
    --- Physical volume ---
    PV Name               /dev/md1
    PE Size               4.00 MiB
    Total PE              3817
    Free PE               0
    Allocated PE          3817
  ```
- VG の縮小  
旧 Disk 側(`/dev/vda7`)を VG から離脱させる。
  ```bash
  $ sudo vgreduce vg00 /dev/vda7
    Removed "/dev/vda7" from volume group "vg00"
  ```
- PV の縮小  
旧 Disk 側(`/dev/vda7`)を PV から離脱させる。
  ```bash
  $ sudo pvdisplay -C
    PV         VG   Fmt  Attr PSize  PFree 
    /dev/md1   vg00 lvm2 a--  14.91g     0 
    /dev/vda7       lvm2 ---  14.92g 14.92g

  $ sudo pvremove /dev/vda7
    Labels on physical volume "/dev/vda7" successfully wiped.
  
  $ sudo pvdisplay -C
    PV         VG   Fmt  Attr PSize  PFree
    /dev/md1   vg00 lvm2 a--  14.91g    0
  ```

#### 縮退構成の RAID1 デバイスへディスクを追加

- パーティションサイズの確認  
`/dev/vda` と `/dev/vdb` が同じであること。
  ```bash
  $ sudo fdisk -l /dev/vd[ab]
  Disk /dev/vda: 16 GiB, 17179869184 bytes, 33554432 sectors
  Units: sectors of 1 * 512 = 512 bytes
  Sector size (logical/physical): 512 bytes / 512 bytes
  I/O size (minimum/optimal): 512 bytes / 512 bytes
  Disklabel type: dos
  Disk identifier: 0x59522a54
  
  Device     Boot   Start      End  Sectors  Size Id Type
  /dev/vda1          4094 33349630 33345537 15.9G  5 Extended
  /dev/vda5  *       4096  1028095  1024000  500M 83 Linux
  /dev/vda6       1030144  2054143  1024000  500M 82 Linux swap / Solaris
  /dev/vda7       2056192 33349630 31293439 14.9G 8e Linux LVM
  
  Disk /dev/vdb: 16 GiB, 17179869184 bytes, 33554432 sectors
  Units: sectors of 1 * 512 = 512 bytes
  Sector size (logical/physical): 512 bytes / 512 bytes
  I/O size (minimum/optimal): 512 bytes / 512 bytes
  Disklabel type: dos
  Disk identifier: 0xa0cf96bd
  
  Device     Boot   Start      End  Sectors  Size Id Type
  /dev/vdb1          4094 33349630 33345537 15.9G  5 Extended
  /dev/vdb5  *       4096  1028095  1024000  500M fd Linux raid autodetect
  /dev/vdb6       1030144  2054143  1024000  500M 82 Linux swap / Solaris
  /dev/vdb7       2056192 33349630 31293439 14.9G fd Linux raid autodetect
  ```
- `/dev/vda` 側のパーティションのタイプを `Linux raid autodetect(fd)` に設定
  ```bash
  $ sudo fdisk /dev/vda
  ```
  `/boot` 用パーティションのタイプを `Linux raid autodetect(fd)` に設定します。
  ```bash
  Command (m for help): t
  Partition number (1,5-7, default 7): 5
  Hex code (type L to list all codes): fd
  
  Changed type of partition 'Linux' to 'Linux raid autodetect'.
  ```
  `LVM PV` 用パーティションのタイプを `Linux raid autodetect(fd)` に設定します。
  ```bash
  Command (m for help): t
  Partition number (1,5-7, default 7): 7
  Hex code (type L to list all codes): fd Linux raid autodetect
  
  Changed type of partition 'Linux' to 'Linux raid autodetect'.
  ```
  設定を確認します。
  ```bash
  Command (m for help): p
  Disk /dev/vda: 16 GiB, 17179869184 bytes, 33554432 sectors
  Units: sectors of 1 * 512 = 512 bytes
  Sector size (logical/physical): 512 bytes / 512 bytes
  I/O size (minimum/optimal): 512 bytes / 512 bytes
  Disklabel type: dos
  Disk identifier: 0x59522a54
  
  Device     Boot   Start      End  Sectors  Size Id Type
  /dev/vda1          2048 33349630 33347583 15.9G  5 Extended
  /dev/vda5  *       4096  1028095  1024000  500M fd Linux raid autodetect
  /dev/vda6       1030144  2054143  1024000  500M 82 Linux swap / Solaris
  /dev/vda7       2056192 33349630 31293439 14.9G fd Linux raid autodetect
  ```
  パーティション情報を書き込みます。
  ```bash
  Command (m for help): w
  The partition table has been altered.
  Calling ioctl() to re-read partition table.
  Syncing disks.
  ```
- RAID1 デバイスへディスクを追加
  ```bash
  $ sudo mdadm /dev/md0 --add /dev/vda5
  mdadm: added /dev/vda5
  ```
  ```bash
  $ sudo mdadm /dev/md1 --add /dev/vda7
  mdadm: added /dev/vda7
  ```
  ```bash
  $ cat /proc/mdstat 
  Personalities : [raid1] [linear] [multipath] [raid0] [raid6] [raid5] [raid4] [raid10] 
  md1 : active raid1 vda7[2] vdb7[0]
        15637440 blocks super 1.2 [2/1] [U_]
        [>....................]  recovery =  4.5% (708928/15637440) finish=4.2min speed=59077K/sec
  
  md0 : active raid1 vda5[2] vdb5[0]
        510976 blocks super 1.2 [2/2] [UU]
  
  unused devices: <none>

  $ sudo mdadm --detail /dev/md0 | grep "State :"
               State : clean
  $ sudo mdadm --detail /dev/md1 | grep "State :"
               State : clean, degraded, recovering 
  ```
 
#### GRUB インストール

- `/dev/vda` 側 Disk へブートローダーをインストール  
後から RAID1 へ追加された側の Disk にもインストールする。本作業は上記の Disk 同期の終了を待つ必要は無い。
  ```bash
  $ sudo grub-install --boot-directory=/boot /dev/vda
  Installing for i386-pc platform.
  Installation finished. No error reported.
  ```

#### swap priority

- `/dev/vda6` と `/dev/vdb6` に同じ値を指定します 
  ```bash
  $ sudo sed -i 's/sw       /sw,pri=10/' /etc/fstab
  $ sudo swapoff -a
  $ sudo swapon -a
  ```

#### 動作確認

- sync の終了
  ```bash
  $ grep kernel: /var/log/syslog | grep " md"
  Apr  1 00:37:50 ubu18x02 kernel: [ 2236.893927] md: recovery of RAID array md0
  Apr  1 00:38:01 ubu18x02 kernel: [ 2248.864113] md: md0: recovery done.
  Apr  1 00:30:12 ubu18x02 kernel: [ 2379.595477] md: recovery of RAID array md1
  Apr  1 00:35:08 ubu18x02 kernel: [ 2675.804310] md: md1: recovery done.
  ```
  ```bash
  $ sudo mdadm --examine /dev/vd[ab]5 | grep State
            State : clean
     Array State : AA ('A' == active, '.' == missing, 'R' == replacing)
            State : clean
     Array State : AA ('A' == active, '.' == missing, 'R' == replacing)
  $ sudo mdadm --examine /dev/vd[ab]7 | grep State
            State : clean
     Array State : AA ('A' == active, '.' == missing, 'R' == replacing)
            State : clean
     Array State : AA ('A' == active, '.' == missing, 'R' == replacing)
  ```
- 再起動  
起動すること。
  ```bash
  $ sudo sync
  $ sudo shutdown -r now
  ```
  ```bash
  $ df -h /boot / /home
  Filesystem             Size  Used Avail Use% Mounted on
  /dev/md0               476M  115M  332M  26% /boot
  /dev/mapper/vg00-lv00   14G  2.0G   12G  15% /
  /dev/mapper/vg00-lv01  894M  3.6M  828M   1% /home
  ```
  ```bash
  $ sudo pvdisplay -C
    PV         VG   Fmt  Attr PSize  PFree
    /dev/md1   vg00 lvm2 a--  14.91g    0
  ```
  ```bash
  $ swapon -s
  Filename                                Type            Size    Used    Priority
  /dev/vdb6                               partition       511996  0       10
  /dev/vda6                               partition       511996  0       10
  ```

## Options

### Example Backup Operation

- env
  ```bash
  $ IAM=$(whoami)
  ```
- command
  ```bash
  $ sudo mkdir -p /home/Backup/Ubuntu16.04LTS/home/${IAM}
  $ sudo chown ${IAM}. /home/Backup/Ubuntu16.04LTS/home/${IAM}
  ```
  ```bash
  $ time for TARGET in .config .gnupg .mozilla .ssh .sylpheed-2.0 .vscode; do
  >   sudo tar -C ${HOME} -zcpf /home/Backup/Ubuntu16.04LTS/home/${IAM}/${TARGET}_$(hostname -s)_$(date +%Y%m%d).tar.gz ${TARGET}/;
  >   LC_ALL=C ls -ld /home/Backup/Ubuntu16.04LTS/home/${IAM}/${TARGET}_$(hostname -s)_$(date +%Y%m%d).tar.gz ${HOME}/${TARGET}/;
  > done
  ```
  ```bash
  $ cd ~/
  $ cp -ip .gitconfig .nvidia-settings-rc mbox \
  > /home/Backup/Ubuntu16.04LTS/home/${IAM}/
  ```
- get hash
  ```bash
  $ cd /home/Backup/Ubuntu16.04LTS/home/${IAM}
  $ sha256sum $(find . -type f) | sudo tee ../backup-files_$(hostname -s)_$(date +%Y%m%d).sha256sum
  $ LC_ALL=C sha256sum -c ../backup-files_$(hostname -s)_$(date +%Y%m%d).sha256sum
  ```

### 'Gave up waiting for suspend/resume device' 対策

`/etc/initramfs-tools/conf.d/resume` ファイルが存在しない。または内容と実際の `swap` の UUID が食い違っている場合に発生する。  
```bash
$ cat /etc/initramfs-tools/conf.d/resume
cat: /etc/initramfs-tools/conf.d/resume: No such file or directory
```
```bash
$ echo RESUME=$(blkid | grep TYPE=\"swap\" | head -n 1 | awk '{print $2}' | sed 's/\"//g') \
> | sudo tee /etc/initramfs-tools/conf.d/resume
RESUME=UUID=69052cd4-0656-4b9e-a738-966ad5318d7d
```
```bash
$ sudo update-initramfs -u -k 'all'
```
