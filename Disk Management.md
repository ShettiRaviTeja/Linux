# Disk Management
- It is the process of managing storage devices in Linux.
- It includes:
  - Creating partitions on disks.
  - Resizing existing partitions.
  - Formatting partitions with different file systems.
  - Mounting and unmounting partitions.
  - Managing RAID arrays.

## Steps to do:
1. First create a disk in a virtual box.
2. Now create the partitions to that disk using parted command.
3. Create the filesystems using mkfs.ext4 /dev/partitionname.
4. Perform disk resizing on that disk partitions.

## Commands
1. parted : Used to create the partitions.
2. mkfs.fsname : Used to create the filesystem.
3. resizepart : Used to resize the partitions.
4. resize2fs (partition) (size) : Used to resize the file system.
5. vi /etc/fstab : Used to insert the record to make the mounting permenant.
6. pvcreate partition : Used to create the physical volume.
7. vgcreate vgname partition1 partition2 : Used to create the volume groups.
8. lvcreate -L size -n lv_name vg_name : Used to create a logical volume from the volume group.
9. mdadm --create arr_name --level=5 --raid-devices=3 /dev/sdc /dev/sdd /dev/sde : Used to create the raid arrays.
10. sudo wipefs -a /dev/sdd : Used to wipe the disk.
11. vgs : List the volume groups.
12. pvs : List the physical volumes.
13. lvs : List the logical volumes.
14. mount /dev/sdc /mout/mfiles : Used to mount the partitions.
15. umount /dev/sdc or umount /mout/mfiles : Used to unmount the partitions.
16. sudo lvextend -L size /dev/my_volgrp/lv_1 : Used to extend the logical volume size.
### Persistent mounting : Making the mounting permanent by inserting its record in the fstab vi.

## RAID in Linux
- RAID stands for Redundant Array of Independent Disks.
- It combines multiple physical disks into one logical storage arrangement to improve:
  - Performance
  - Data redundancy
  - Storage availability
- Different RAID levels provide different benefits.

### RAID 0 : Striping
- It distributes data across multiple disks.
- Example:
  - Disk 1: A1 B1 C1
  - Disk 2: A2 B2 C2
- Advantages:
  - High read/write performance.
  - Full combined capacity is available.
- Disadvantages:
  - No redundancy.
  - If one disk fails, the entire array's data may be lost.
- Minimum disks: 2.

### RAID 1 : Mirroring
- RAID 1 stores identical data on two disks.
- Example:
  - Disk 1 : A B C
  - Disk 2 : A B C
- Advantages:
  - Data redundancy.
  - Can continue operating if one disk fails.
- Disadvantages:
  - Only half of the total raw capacity is available with two equal-sized disks.
- Minimum disks: 2.

### RAID 5 : Striping with parity
- RAID 5 distributes data and parity information across disks.
- Example:
  - Disk 1: A1 B1 Cp
  - Disk 2: A2 Bp C1
  - Disk 3: Ap B2 C2
- Ap, Bp, Cp represent parity information.
- Advantages:
  - Good read performance.
  - Can tolerate one disk failure.
  - More storage-efficient than RAID 1.
- Disadvantages:
  - Write operations have parity overhead.
  - Rebuilding can take time.
- Minimum disks: 3.

### RAID 6 : Double Parity
- It uses two sets of parity information.
- Advantages:
  - Can tolerate two disk failures.
  - Suitable for larger storage systems where additional redundancy is important.
- Minimum disks: 4.

### RAID 10 : Combination of RAID 1 and RAID 0
- RAID 10 combines mirroring and striping.
- It provides:
  - Good Performance
  - Good redundancy
- Minimum disks: 4
