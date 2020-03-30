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

![Software-RAID.configuration](./images/Software-RAID.configuration.drawio.png)

## OS インストール時

- ディスクのパーティショニング

**手動** を選択する。

![OS-Install.Partition-Manual](./images/Software-RAID.OS-Install.Partition-Manual.png)

2本の Disk のパーティションを同じ容量に切った後に **Configure softwate RAID** を選択する。  
※例では仮想ディスクなので問題は無いが、物理ディスクの場合は故障後に入れ替えた HDD が誤差の範囲で小さい場合を考慮して末尾に 100MB 程度の未使用領域を残す事を推奨する。

![OS-Install.Partition-Disks](./images/Software-RAID.OS-Install.Partition-Disks.png)

- Multiple Device の作成

`/dev/vda5` と `/dev/vdb5` を選択し `/dev/md0` を作成する。

![OS-Install.create-md0](./images/Software-RAID.OS-Install.create-md0.png)

`/dev/vda7` と `/dev/vdb7` を選択し `/dev/md1` を作成する。

![OS-Install.create-md1](./images/Software-RAID.OS-Install.create-md1.png)

- Mount Point(/boot)

作成した `/dev/md0` を `/boot` として割り当てる。今時は `ext4` でも良い筈だが、例では念の為に `ext2` (任意) としている。

![OS-Install.MountPoint-md0](./images/Software-RAID.OS-Install.MountPoint-md0.png)

- Mount Point(LVM)

作成した `/dev/md1` を LVM の物理ボリュームとして割り当てる。

![OS-Install.MountPoint-md0](./images/Software-RAID.OS-Install.MountPoint-md1.png)

**Configure the Logical Volume Manager** を選択し、 `/` と `/home` を割り当てる。

![OS-Install.Configure-LVM](./images/Software-RAID.OS-Install.Configure-LVM.png)

**Finish partitioning and write changes to disk** を選択する。

![OS-Install.FinishPartitioning](./images/Software-RAID.OS-Install.FinishPartitioning.png)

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
![Rescue-a-broken-system](./images/Software-RAID.OS-ReInstall.Rescue-a-broken-system.png)
- 使用するファイルシステムは **Do not use a root file system** を選択  
![Do-not-use-a-root-file-system](./images/Software-RAID.OS-ReInstall.Do-not-use-a-root-file-system.png)
- Rescue mode の **Execute a shell in the installer enviroment** を選択  
![Execute-a-shell-in-the-installer-enviroment](./images/Software-RAID.OS-ReInstall.Execute-a-shell-in-the-installer-enviroment.png)
- **Continue** を選択すると Shell が立ち上がる  
![No-file-Executeing-a-shell.png](./images/Software-RAID.OS-ReInstall.No-file-Executeing-a-shell.png)
- 起動した Shell で以下のコマンドを実行  
![Rescue-mode-Shell](./images/Software-RAID.OS-ReInstall.Rescue-mode-Shell.png)
- RAIDメタデータの削除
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

### OS 再インストールの実施

#### 概要
- 片側の Disk(/dev/vda) のみを指定して再インストールを実施する
- もう一方の Disk(/dev/vdb) は **引き継ぎたいファイル** が保存されている事になるので再インストール時には指定しない

#### OS 再インストール

- **Manual** を選択する  
![OS-ReInstall.Partition-Manual](./images/Software-RAID.OS-ReInstall.Partition-Manual.png)
- 片側の Disk(/dev/vda5)を `/boot` として指定  
![](./images/Software-RAID.OS-ReInstall.Partition-vda5.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-vda5-boot.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-vda7.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-vda7-lvm.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Configure-the-LVM.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Create-VG.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-VG-Name.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Select-PV.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Create-LV00.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV00.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-LV-Name-LV00.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-LV-Size-LV00.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Create-LV01.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV01.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-LV-Name-LV01.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-LV-Size-LV01.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-LVM-Configration-Finish.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV00-root.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Setup-VG00-LV00-root.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Select-VG00-LV01-home.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Setup-VG00-LV01-home.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Finish-and-Write.png)  
![](./images/Software-RAID.OS-ReInstall.Partition-Finish-and-Write-Continue.png)  
![](./images/Software-RAID.OS-ReInstall.Install-the-GRUB.png)  
![](./images/Software-RAID.OS-ReInstall.Install-the-GRUB-vda.png)  
![](./images/Software-RAID.OS-ReInstall.Finish-the-Instllation.png)  

### OS 再インストール後作業

- 状態確認
```bash
$ df -h
Filesystem             Size  Used Avail Use% Mounted on
udev                   966M     0  966M   0% /dev
tmpfs                  200M  708K  199M   1% /run
/dev/mapper/vg00-lv00   14G  1.8G   12G  14% /
tmpfs                  997M     0  997M   0% /dev/shm
tmpfs                  5.0M     0  5.0M   0% /run/lock
tmpfs                  997M     0  997M   0% /sys/fs/cgroup
/dev/mapper/vg00-lv01  945M  2.5M  878M   1% /home
/dev/vda5              354M   77M  259M  23% /boot
tmpfs                  200M     0  200M   0% /run/user/1000

$ swapon -s
Filename                                Type            Size    Used    Priority
/dev/vdb6                               partition       498684  0       -2
/dev/vda6                               partition       498684  0       -3

$ lsblk
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sr0              11:0    1  921M  0 rom
vda             252:0    0   16G  0 disk
├─vda1        252:1    0    1K  0 part
├─vda5        252:5    0  365M  0 part /boot
├─vda6        252:6    0  487M  0 part [SWAP]
└─vda7        252:7    0 15.2G  0 part
  ├─vg00-lv00 253:0    0 14.2G  0 lvm  /
  └─vg00-lv01 253:1    0  976M  0 lvm  /home
vdb             252:16   0   16G  0 disk
├─vdb1        252:17   0    1K  0 part
├─vdb5        252:21   0  365M  0 part
├─vdb6        252:22   0  487M  0 part [SWAP]
└─vdb7        252:23   0 15.2G  0 part

$ cat /proc/mdstat
Personalities : [linear] [multipath] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10]
unused devices: <none>
```
- 引き継ぎたいファイルが存在していないこと
```bash
$ ls -l ~/Work/TakeOver
ls: cannot access '/home/ubuntu/Work/TakeOver': No such file or directory
```

#### 旧ディスクのマウント

旧ディスク(`/dev/vdb`)上に保存されている **引き継ぎたいファイル** を退避します。

- 旧ディスクのみで縮退構成の RAID1 デバイスを作成
  ```bash
  $ sudo mdadm --create /dev/md125 --verbose --level=1 --raid-devices=2 /dev/vdb7 missing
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
  ```
- 旧ディスク上の LV を有効化
  ```bash
  $ sudo vgscan
    Reading volume groups from cache.
    Found volume group "vg00vdb" using metadata type lvm2
    Found volume group "vg00" using metadata type lvm2
  
  $ sudo vgdisplay -C
    VG      #PV #LV #SN Attr   VSize  VFree
    vg00      1   2   0 wz--n- 15.16g    0
    vg00vdb   1   2   0 wz--n- 15.15g    0

  $ sudo lvscan
    ACTIVE            '/dev/vg00vdb/lv00' [14.30 GiB] inherit
    ACTIVE            '/dev/vg00vdb/lv01' [868.00 MiB] inherit
    ACTIVE            '/dev/vg00/lv00' [<14.21 GiB] inherit
    ACTIVE            '/dev/vg00/lv01' [976.00 MiB] inherit
  ```
- 旧ディスクをマウント
  ```bash
  $ sudo mount /dev/vg00vdb/lv01 /mnt/
  ```
- 引き継ぎたいファイルの確認
  ```bash
  $ ls -ln /mnt/ubuntu/Work/TakeOver/{,etc}
  /mnt/ubuntu/Work/TakeOver/:
  total 12
  drwxr-xr-x 2    0    0 4096 Mar 28 19:53 etc
  -rw-rw-r-- 1 1000 1000  972 Mar 28 19:54 lsblk.20200328T1954
  -rw-rw-r-- 1 1000 1000  278 Mar 28 19:54 proc.mdstat.20200328T1954
  
  /mnt/ubuntu/Work/TakeOver/etc:
  total 4
  -rw-r--r-- 1 0 0 862 Mar 27 15:15 mdadm.conf.ubu18x02
  ```

#### 旧ディスクのパーティション

旧ディスクを新ディスクと同様に切り直す。

- LV の停止
  ```bash
  $ sudo lvscan
    ACTIVE            '/dev/vg00vdb/lv00' [14.30 GiB] inherit
    ACTIVE            '/dev/vg00vdb/lv01' [868.00 MiB] inherit
    ACTIVE            '/dev/vg00/lv00' [<14.21 GiB] inherit
    ACTIVE            '/dev/vg00/lv01' [976.00 MiB] inherit
  
  $ sudo lvchange --available n /dev/vg00vdb/lv00
  $ sudo lvchange --available n /dev/vg00vdb/lv01
  
  $ sudo lvscan 
    inactive          '/dev/vg00vdb/lv00' [14.30 GiB] inherit
    inactive          '/dev/vg00vdb/lv01' [868.00 MiB] inherit
    ACTIVE            '/dev/vg00/lv00' [<14.21 GiB] inherit
    ACTIVE            '/dev/vg00/lv01' [976.00 MiB] inherit
  ```
- RAID アレイの停止
  ```bash
  $ cat /proc/mdstat
  $ sudo mdadm --misc --stop /dev/md125
  ```
- RAID メタデータの削除
  ```bash
  $ sudo mdadm --zero-superblock /dev/vdb7
  ```

#### 旧ディスクの Multiple Devices 化

旧ディスクのみで縮退構成の RAID1 デバイスを作成する。

#### 縮退構成の RAID1 デバイスへファイルをコピー

#### 縮退構成の RAID1 デバイスからの起動

#### 縮退構成の RAID1 デバイスへディスクを追加

#### GRUB インストール
