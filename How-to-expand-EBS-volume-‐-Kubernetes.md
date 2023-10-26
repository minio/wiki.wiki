## Increase EBS volume size

TODO
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/step3-increase-size-of-data-volume.html

Edit PVC, increase desired size

## Get a shell in the container

Get container ID from the pod description

`kubectl describe pod <podname> -n <tenant namespace>`

Get a shell in the host node, once in the host:

List containers in kubernetes

`ctr -n k8s.io c ls`

Run shell as root in container

`runc --root /run/containerd/runc/k8s.io/ exec -t -u 0 <container id> sh`

Create Centos repo to install utilities

```sh
cat <<EOF >> /etc/yum.repos.d/centos.repo
[base-8]
name=CentOS 8 - $basearch - Base
baseurl=http://mirrors.kernel.org/centos/8-stream/BaseOS/$basearch/os/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-Official
[appstream-8]
name=CentOS 8 - $basearch - AppStream
baseurl=http://mirrors.kernel.org/centos/8-stream/AppStream/$basearch/os/
gpgcheck=1
enabled=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-Official
```
Download GPG keys

`curl -L https://www.centos.org/keys/RPM-GPG-KEY-CentOS-Official -o /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-Official`

Install utilities

`microdnf install cloud-utils-growpart xfsprogs --nodocs`

List block devices

```
sudo lsblk

NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
nvme1n1       259:0    0  30G  0 disk /data
nvme0n1       259:1    0  16G  0 disk
└─nvme0n1p1   259:2    0   8G  0 part /
└─nvme0n1p128 259:3    0   1M  0 part
```

(Optional) If drive is partitioned, expand the partition

```sh
growpart /dev/nvme0n1 1

# see new partition size
lsblk

NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
nvme1n1       259:0    0  30G  0 disk /data
nvme0n1       259:1    0  16G  0 disk
└─nvme0n1p1   259:2    0  16G  0 part /
└─nvme0n1p128 259:3    0   1M  0 part
```

Show filesystem to see is already extended to new size

```sh
df -hT

Filesystem      Type  Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  xfs   8.0G  1.6G  6.5G  20% /
/dev/nvme1n1    xfs   8.0G   33M  8.0G   1% /data
...
```

Growth xfd filesystem 

`xfs_growfs -d /`


