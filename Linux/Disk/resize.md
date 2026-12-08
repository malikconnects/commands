# 1. Update/resize attached the storage (virtual box)

## 1.1 Check the current file Partitions and mount devices. 
`lsblk`

## 1.2. check the file system and storage usage.
`df -h`

-----

## 1.3. If storage is increased overall sda and sum of sda1 to sda'n' does not match the sda, partitions remains old sizes, then
`sudo growpart sda 3` where 3 is the sda3 (current root) for me. 

## 1.4. Recheck the partitions and storage.
`
lsblk
df -h
`
when checked, that storage of partition will be increased to new size. But make sure to check file systems if root storage is increased or not. 
immediately `df -h`. 

----
<hr>
----

# 2. If fileSystem and partitions size mismatch. 

## 2.1 Check the file system format of which you wanted to extend, sda3.
`df -Th /`
where, 'T' is to show the filesystem format. 'h' for human readable.

* if Ext4:
  `sudo resize2fs /dev/sda3`

* if Xfs: 
  `sudo xfs_growfs /`
### 2.1.1 verify file size.
`df -Th /` or `df -h`
