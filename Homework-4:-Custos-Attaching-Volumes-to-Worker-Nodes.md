### Attach 3 10 GB volumes to each VM

#### Step 0 - Create mount point directories
```
sudo mkdir /bitnami
sudo mkdir /bitnami/mysql
sudo mkdir /bitnami/postgresql
sudo mkdir /hashicorp
sudo mkdir /hashicorp/consul
```

#### Step 1 - Change /etc/fstab
```
sudo vi /etc/fstab
```

![etc_fstab2](https://user-images.githubusercontent.com/41895348/164888196-b76d5238-3a7d-4303-a59f-ac2df96b7df1.jpg)


#### Step 2 - Check if drive is present
```
sudo fdisk -l
``` 

#### Step 3 - Unmount drive
```
sudo umount /media/volume/sdb
sudo umount /media/volume/sdc
sudo umount /media/volume/sdd
```

#### Step 4 - Mount drive to path changed in /etc/fstab
```
sudo mount -o noatime /dev/sdb /bitnami/mysql
sudo mount -o noatime /dev/sdc /bitnami/postgresql
sudo mount -o noatime /dev/sdd /hashicorp/consul
```

#### Step 5 - Check if the volume is attached to the mount point directory set in Step 0
```
df -h
```

#### Step 6 - Restart the system at the end
```
sudo reboot
```

#### Check ```df -h``` after restart

![dfh](https://user-images.githubusercontent.com/41895348/164888211-63adb2b2-1747-4441-8c6f-4d2fc2d511cc.jpg)
