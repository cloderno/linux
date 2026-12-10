Once the Power-On Self Test is complete, control of the system passes from BIOS to the bootloader. The bootloader is a small program stored on one of the system's storage devices, typically a hard disk or solid-state drive.

On traditional BIOS/MBR systems, the boot loader resides in the boot sector. On more modern systems that use the (Unified) Extensible Firmware Interface (EFI or UEFI), it is stored in the EFI partition. Up to this point, the computer has not yet accessed its mass storage devices. Afterward, the system retrieves information such as current date, time, and hardware configuration from the CMOS. This small battery-powered memory chip retains data when the system is powered off.

	GRUB - (Grand Unified Boot Loader) - the most common boot loader for Linux distributions.
	ISOLINUX - used for booting from removable media such as CDs or USB drive
	DAS U-Boot - commonly used for embedded systems and appliances

![[Pasted image 20261210142035.png]]

Grub also can provide a Graphical User Interface. You can select another kernel version, or boot another operating system.

![[Pasted image 20261210143752.png|504]]
