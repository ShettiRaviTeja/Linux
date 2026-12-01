# Linux Boot Process
## What is boot process?
- The boot process is the sequence of operations that takes place when you switch on a computer or restart a Linux server.
- During booting, Linux:
  - Checks the hardware.
  - Finds and loads the bootloader.
  - Loads the Linux kernel.
  - Initializes hardware and memory.
  - Starts the first system process.
  - Starts system services.
  - Provides a login prompt.

## Stages of the Linux boot process
### Stage 1: BIOS/UEFI - Hardware Initialization
- When you power on your computer, the first component that starts is BIOS or UEFI firmware.
- BIOS stands for Basic Input/Output System.
    - It is firmware stored on the motherboard that initializes hardware and starts the boot process.
- UEFI stands for Unified Extensible Firmware Interface.
    - It is the modern replacement for traditional BIOS firmware.
- Both perform hardware initialization and help locate a bootable device.

- What happens during this stage?
1. You switch on the computer.
2. BIOS/UEFI firmware starts.
3. It performs POST.
4. It initializes hardware.
5. It identifies the configured boot device.
6. It transfers control to the bootloader.

- POST : Power-On Self-Test
  - It checks whether essential hardware components are functioning. (RAM, CPU, Keyboard, Storage devices)

### Stage 2: Bootloader - GRUB2
- After hardware initialization, the firmware starts the bootloader.
- GRUB stands for Grand Unified Bootloader.
- Its main responsibility is to load the Linux kernel and initial RAM filesystem.

- What does GRUB2 do?
1. Displays the boot menu if configured.
2. Allows you to select an operating system or kernel.
3. Loads the selected Linux kernel.
4. Loads the initial RAM filesystem (initramfs).
5. Passes boot parameters to the kernel.

### Stage 3: Kernel Loading
- After GRUB2 loads the kernel, the Linux kernel starts executing.
- The kernel is the core component of the Linux operating system.
- Its responsibilities include:
  - Process management.
  - Memory management.
  - Device management.
  - Filesystem management.
  - CPU scheduling.
  - Hardware communication.
- What happens when the kernel starts?
1. It decompresses and initializes itself.
2. It initializes memory management.
3. It detects and initializes hardware.
4. It initializes device drivers.
5. It prepares the system to mount the root filesystem.
6. It starts the first userspace process.

### Stage 4: initramfs - Initial RAM Filesystem
- It is a temporary filesystem loaded into RAM during the boot process.
- It contains essential tools, scripts and drivers required to prepare the actual root filesystem.
- Why do we need initramfs?
  - Imagine your Linux root filesystem is located on an LVM logical volume.
  - The kernel needs the appropriate storage drivers and tools to discover and activate that            logical volume.
  - But those tools may not yet be available because the actual root filesystem hasn't been mounted.
  - Initramfs solves this problem.
- It provides the necessary tools to:
  1. Load essential drivers.
  2. Discover storage devices.
  3. Activate LVM volumes when needed.
  4. Assemble RAID devices when needed.
  5. Locate the actual root filesystem.
  6. Prepare the root filesystem for mounting.
- Once the actual root filesystem is ready, the system switches from initramfs to the real root filesystem.

### Stage 5: systemd - First Userspace Process
- After the kernel prepares the root filesystem, it starts the first userspace process.
- On modern Oracle Linux systems, this process is generally: systemd (PID 1)
- Check it: ps -p 1 -o pid,comm,args
- systemd is the system and service manager used by modern Linux distributions.
- For example, after systemd starts, it may start:
  - SSH service.
  - NetworkManager.
  - Firewall service.
  - Logging services.
  - Database services.
- Check the status of systemd: systemctl status
- Check the default boot target: systemctl get-default

### Stage 6: Login Prompt
- Once the required services and startup targets are ready, Linux presents a login screen or terminal login prompt.
- You enter your username and password.
- After successful authentication, you receive a shell.
- Now you can execute Linux commands.

## Complete Linux boot process 
  Power ON
      |
      v
  BIOS / UEFI
      |
      v
  POST (Hardware Check)
      |
      v
  Bootloader (GRUB2)
      |
      v
  Linux Kernel
      |
      v
  initramfs
      |
      v
  Root Filesystem
      |
      v
  systemd (PID 1)
      |
      v
  System Services
      |
      v
  Login Prompt


# Linux Boot Options
- Boot options allow an administrator to control how Linux starts.
- For example:
  - Start Linux in normal mode.
  - Start Linux in rescue mode.
  - Start Linux in emergency mode.
  - Select a different kernel.
  - Troubleshoot startup problems.
  - Change kernel boot parameters.
- Most commonly, you access these options through the GRUB2 boot menu.
## How to access GRUB boot options
- When starting your Oracle Linux virtual machine:
  1. Restart the virtual machine.
  2. Display the GRUB menu.
  3. Select the required kernel entry.
  4. Press e to edit the boot entry temporarily.
  5. Locate the line beginning with linux or linuxefi (depending on the GRUB configuration).
  6. Add or modify kernel parameters.
  7. Press Ctrl + X or F10 to boot.
- Important: Changes made this way generally apply only to that boot. They do not permanently modify the GRUB configuration.
## Important boot modes
### Normal Mode
- This is the standard Linux boot mode.
- It starts the normal system services and provides the usual login environment.
### Rescue mode
- Rescue mode is used to troubleshoot and repair a Linux system.
- For example:
  - Repair filesystem configuration.
  - Troubleshoot boot problems.
  - Recover system configuration.
  - Access a damaged installation.
- systemctl isolate rescue.target : This switches the running system to rescue mode.
- It generally provides a limited environment with essential services.
### Emergency mode
- Emergency mode provides a more minimal environment than rescue mode.
- It is useful when the system cannot boot normally or rescue mode is insufficient.
- systemctl isolate emergency.target : It provides a minimal shell environment for troubleshooting.
- Important: Emergency mode may provide a read-only root filesystem. You may need to remount it read-write before making changes, depending on the situation.
### Single-user mode
- Single-user mode is a traditional name for a minimal maintenance environment, historically associated with SysV runlevel 1.
- It is used for administrative maintenance.
- systemctl isolate rescue.target
- You may encounter older boot parameters such as: single or 1.
### Selecting an older kernel
- Suppose you updated your Linux kernel and the new kernel causes boot problems.
- You can use GRUB to select an older installed kernel.
- Steps:
  1. Restart Linux.
  2. Open GRUB.
  3. Select Advanced options.
  4. Select an older kernel.
  5. Boot the system.
- This is useful when a kernel update introduces compatibility problems.

# Initiating and Shutting Down the Systetm (init 0-6)
- Historically, init was the first process started by the Linux kernel.
- It has PID 1.
- Traditional Linux systems used SysV init to manage startup and shutdown.
- Modern Linux distributions, including Oracle Linux, generally use systemd instead.
- You may still encounter traditional runlevel commands in Linux training and older scripts.
## What are runlevels?
- Runlevels represent different operating modes of a Linux system in traditional SysV init.
- There are seven traditional runlevels, numbered from 0 to 6.
  - 0 : Halt / Shutdown
  - 1 : Single-user / Maintenance mode
  - 2 : Multi-user mode
  - 3 : Full multi-user mode with networking, usually without graphical login.
  - 4 : Unused or user-defined
  - 5 : Multi-user mode with graphical interface
  - 6 : Reboot

### Change the default target
- sudo systemctl set-default graphical.target

## Important Linux shutdown and reboot commands
###  Shutdown immediately
- sudo shutdown now
### Shutdown after 5 minutes
- sudo shutdown +5
### Shutdown at a particular time
- sudo shutdown 22:30
### Cancel a scheduled shutdown
- sudo shutdown -c
### Reboot immediately
- sudo reboot
### Power off the system
- sudo poweroff
### Halt the system
- sudo halt
### Shutdown with a message
- sudo shutdown +5 "Server maintenance in 5 minutes"
