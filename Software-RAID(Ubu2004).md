# Software RAID

## はじめに

- 動作確認環境は Ubuntu18.04/20.04
  ```bash
  $ lsb_release -irc
  Distributor ID: Ubuntu
  Release:        18.04
  Codename:       bionic
  ```
  ```bash
  $ lsb_release -irc
  Distributor ID: Ubuntu
  Release:        20.04
  Codename:       focal
  ```
- [Software RAID(Ubuntu18.04)](./Software-RAID(ubu1804)) のサブセット

## シナリオ

1. Ubuntu 18.04 => 20.04 の移行を Upgrade ではなく 上書きインストールで行う
    - `/home` 配下のみはデータ移行

## Ubuntu 18.04 => 20.04 の移行 (上書きインストール)

### 概要

- 片側の Disk(/dev/vda) のみを指定して再インストールを実施する
- もう一方の Disk(/dev/vdb) は **引き継ぎたいファイル** が保存されている事になるので再インストール時には指定しない

### OS 再インストール前作業

- Ubuntu インストールメディアから起動し [RAIDメタデータの削除](./Software-RAID(ubu1804)#raidメタデータの削除) を実施する
- RAIDメタデータの削除後に片側の Disk(/dev/vda)に LVM を構築
  - fdisk
    `Type` を `fd` から `83` や `8e` へ変更
    ```bash
    ~ # fdisk -l /dev/vda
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
  - LVM
    `/` と `/home` の領域を作成する。
    ```bash
    ~ # pvcreate /dev/vda7
    ~ # gvcreate vg00 /dev/vda7
    ~ # lvcreate --size  14G --name lv00 vg00
    ~ # lvcreate --size 940M --name lv01 vg00
    ```
- reboot
  ```bash
  # exit
  ```

### Ubuntu 20.04 のインストール

- CD boot  
![00_cd-boot](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.00_cd-boot.png)  
- **Install Ubuntu** を選択  
![01_Welcome](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.01_Welcome.png)  
- **使用しているキーボード** を選択  
![02_Keyboard-layout](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.02_Keyboard-layout.png)  
- **インストールする内容** を選択  
![03_Other-Software](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.03_Other-Software.png)  
- **Sumething else** を選択  
![04_Installation-Type](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.04_Installation-Type.png)  
- Partition(/boot)  
![05_Edit-Partition-boot](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.05_Edit-Partition-boot.png)  
- Partition(/)  
![06_Edit-Partition-root](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.06_Edit-Partition-root.png)  
- Partition(/home)  
![07_Edit-Partition-home](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.07_Edit-Partition-home.png)  
- Partition  
![08_Edit-Partition](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.08_Edit-Partition.png)  
![09_Sumething-else](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.09_Sumething-else.png)  
- **地域** を選択  
![10_Where-are-you](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.10_Where-are-you.png)  
- **ユーザ情報** を入力  
![11_Your-name](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.11_Your-name.png)  
- インストール中...  
![12_Installing](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.12_Installing.png)  
- Installation Complete  
![13_Installation-Complete](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.13_Installation-Complete.png)  

### OS 再インストール後作業の準備

- Livepatch  
![14_Welcome-Livepatch](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.14_Welcome-Livepatch.png)  
- Help improve Ubuntu  
![15_Welcome-Help-improve](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.15_Welcome-Help-improve.png)  
- Privacy  
![16_Welcome-Privacy](./images/Operation-Manual/Ubuntu2004/Software-RAID.OS-ReInstall.16_Welcome-Privacy.png)  
- 作業ログの取得
```bash
$ mkdir -p ~/Work/logs
$ dpkg -l > ~/Work/logs/dpkg-l_$(hostname -s)_$(date +%Y%m%dT%H%M).out
$ script -a ~/Work/logs/config-1st_$(hostname -s)_$(date +%Y%m%dT%H%M).log
```
- netplan
```bash
$ sudo mv -i /etc/netplan/01-network-manager-all.yaml{,_20200423T1643.orig}
$ sudo vi /etc/netplan/60-physInterfaces.yaml
$ sudo netplan --debug generate
$ sudo netplan apply
```
- proxy
```bash
$ PROXY_HOST="192.0.2.80"
$ PROXY_PORT="8080"
$ { \
> echo "Acquire::http::Proxy \"http://${PROXY_HOST}:${PROXY_PORT}/\";"; \
> echo "Acquire::https::Proxy \"http://${PROXY_HOST}:${PROXY_PORT}/\";"; \
> } | sudo tee /etc/apt/apt.conf.d/90aptproxy
```
- openssh-server
```bash
$ sudo apt-get update
$ sudo apt-get install --no-install-recommends openssh-server
```
- mdadm/dump
```bash
$ apt-cache policy mdadm dump
$ sudo apt-get install --no-install-recommends mdadm dump
$ ls -l /boot/initrd.img-$(uname -r)
-rw-r--r-- 1 root root 54201255 May  6 23:32 /boot/initrd.img-5.4.0-26-generic
```

### OS 再インストール後作業

[OS 再インストール後作業](./Software-RAID(ubu1804)#os-再インストール後作業) を実施する。

## 付録

### Ubuntu 18.04 導入済み環境の作成

- Clone 元をシャットダウン
```bash
$ hostname -s
ubu18x02
$ sudo shutdown -h now
```
- KVM Host
```bash
$ sudo lvdisplay -C | grep ubu18x02
  vdisk_ubu18x02_disk0 vg_vm00  -wi-a-----  16.00g                                                    
  vdisk_ubu18x02_disk1 vg_vm00  -wi-a-----  16.00g

$ sudo lvcreate --size 16G --name vdisk_ubu20x02_disk0 vg_vm00
$ sudo lvcreate --size 16G --name vdisk_ubu20x02_disk1 vg_vm00
```
- Image Export
```bash
$ ls -l /dev/mapper/vg_vm00-vdisk_ubu{18,20}x02_disk{0,1}
lrwxrwxrwx 1 root root 8 May  6 08:37 /dev/mapper/vg_vm00-vdisk_ubu18x02_disk0 -> ../dm-23
lrwxrwxrwx 1 root root 8 May  6 08:37 /dev/mapper/vg_vm00-vdisk_ubu18x02_disk1 -> ../dm-24
lrwxrwxrwx 1 root root 8 May  6 08:47 /dev/mapper/vg_vm00-vdisk_ubu20x02_disk0 -> ../dm-29
lrwxrwxrwx 1 root root 8 May  6 08:47 /dev/mapper/vg_vm00-vdisk_ubu20x02_disk1 -> ../dm-30

$ LC_ALL=C sudo time dd if=/dev/mapper/vg_vm00-vdisk_ubu18x02_disk0 \
                        of=/dev/mapper/vg_vm00-vdisk_ubu20x02_disk0 bs=4M
4096+0 records in
4096+0 records out
17179869184 bytes (17 GB, 16 GiB) copied, 294.063 s, 58.4 MB/s
0.04user 41.19system 4:54.09elapsed 14%CPU (0avgtext+0avgdata 5644maxresident)k
33554432inputs+33554432outputs (0major+1094minor)pagefaults 0swaps

$ LC_ALL=C sudo time dd if=/dev/mapper/vg_vm00-vdisk_ubu18x02_disk1 \
                        of=/dev/mapper/vg_vm00-vdisk_ubu20x02_disk1 bs=4M

```
- Destination VM define
```bash
$ virsh dumpxml ubu18x02 > /tmp/ubu18x02.xml
$ sed 's/ubu18x02/ubu20x02/g' /tmp/ubu18x02.xml > /tmp/ubu20x02.xml
$ sed -i 's/1f:fa:64/1f:fa:66/' /tmp/ubu20x02.xml
$ sed -i 's/<uuid>/<!--\n  <uuid>/' /tmp/ubu20x02.xml
$ sed -i 's/<\/uuid>/<\/uuid>\n  -->/' /tmp/ubu20x02.xml
$ diff -us /tmp/ubu{18,20}x02.xml
```
```bash
$ virsh define /tmp/ubu20x02.xml
$ virsh start ubu20x02 --console
```
