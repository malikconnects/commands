# Update/resize attached the storage (virtual box)

## 1. Check the current file Partitions and mount devices. 
`lsblk`

## 2. check the file system and storage usage.
`df -h`

-----

## 3. If storage is increased overall sda and sum of sda1 to sda'n' does not match the sda, partitions remains old sizes, then
`sudo growpart sda 3` where 3 is the sda3 (current root) for me. 

## 4. Recheck the partitions and storage.
`
lsblk
df -h
`
