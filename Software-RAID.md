# Software RAID

## はじめに

- 動作確認環境は Ubuntu18.04

## シナリオ

1. OS インストール時にインストーラのウィザードから HDD 2台で RAID1 を構築
1. OS 再インストール時に片側の HDD から `/home` 配下の引き継ぎたいファイルを救済

## RAID1 構成例

- RAID1 なので Device は2個以上
- Patition
  - `/dev/md0` (/boot) 用として `/dev/vd{a,b}5`
  - `/dev/md1` (LVM) 用として `/dev/vd{a,b}7`
  - `swap` 用として別 Device に複数(`/dev/vd{a,b}6`)設定すると RAID0 の効果が有る
- Mount Point を `/boot` `/` `/home` に分けない場合は Multiple Device は1つ(md0 のみ)として読み替える

![Software-RAID.configuration](wiki/images/Software-RAID.configuration.drawio.png)

## OS インストール時

- ディスクのパーティショニング

**手動** を選択する。

![OS-Install.Partition-Manual](wiki/images/Software-RAID.OS-Install.Partition-Manual.png)

2本の Disk のパーティションを同様に切った後に **Configure softwate RAID** を選択する。

※例では仮想ディスクなので問題は無いが、物理ディスクの場合は故障後に入れ替えた HDD が誤差の範囲で小さい場合を考慮して末尾に 100MB 程度の未使用領域を残す事を推奨する。

![OS-Install.Partition-Disks](wiki/images/Software-RAID.OS-Install.Partition-Disks.png)

- Multiple Device の作成

`/dev/vda5` と `/dev/vdb5` を選択し `/dev/md0` を作成する。

![OS-Install.create-md0](wiki/images/Software-RAID.OS-Install.create-md0.png)

`/dev/vda7` と `/dev/vdb7` を選択し `/dev/md1` を作成する。

![OS-Install.create-md1](wiki/images/Software-RAID.OS-Install.create-md1.png)

- Mount Point(/boot)

作成した `/dev/md0` を `/boot` として割り当てる。今時は `ext4` でも良い筈だが、例では念の為に `ext2` (任意) としている。

![OS-Install.MountPoint-md0](wiki/images/Software-RAID.OS-Install.MountPoint-md0.png)

- Mount Point(LVM)

作成した `/dev/md1` を LVM の物理ボリュームとして割り当てる。

![OS-Install.MountPoint-md0](wiki/images/Software-RAID.OS-Install.MountPoint-md1.png)

**Configure the Logical Volume Manager** を選択し、 `/` と `/home` を割り当てる。

![OS-Install.Configure-LVM](wiki/images/Software-RAID.OS-Install.Configure-LVM.png)

**Finish partitioning and write changes to disk** を選択する。

![OS-Install.FinishPartitioning](wiki/images/Software-RAID.OS-Install.FinishPartitioning.png)

## OS 再インストール時
