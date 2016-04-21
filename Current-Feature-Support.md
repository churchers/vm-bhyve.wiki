A (fairly) complete list of the functionality that vm-bhyve currently supports. Unless noted, all features are available for all types of guest.

##### Simple configuration files that can be easily edited by hand

All the configuration for guests is stored in simple rc style text files. This means the settings for a guest - number of cpu cores, memory, network configuration, etc - can be changed easily by opening the file in a text editor. We even provide a simple command that automatically opens a guest configuration file in your default text editor - 

    # vm configure guestname

##### FreeBSD guests (including FreeBSD based software like pfSense)

We support any guests that can be loaded using the `bhyveload` loader. These guests just need the `loader="bhyveload"` option setting in the configuration file.

##### Linux / OpenBSD / NetBSD guests.

We support any pretty much any guest that can be started using `grub-bhyve`. Most of the non-debug command line options available for `grub-bhyve` can be set using guest configuration options. Custom grub commands can also be specified directly in the guest configuration file, which are used to generate a custom grub bootloader menu.

##### Windows guests

Windows guests are supported by enabling UEFI mode with `uefi="yes". These guests only support up to 3 disks due to UEFI firmware limitations, but otherwise support all the same features as any other guest.

##### SmartOS guests

SmartOS does not install a bootloader or kernel to the hard disk. It is designed to be run from ISO/network and only uses the hard disk for storage of zones and virtual machines. Because of this SmartOS will only boot when run in install mode. 

While it works, we generally consider SmartOS to be a bare-metal hypervisor and so do not consider first-class support to be a priority.

##### Guest templates that can be used to specify config/disks/networking/etc for new guests


 - Support for running on ZFS, or any other file system
 - Multiple datastores - Create multiple locations to store virtual machine data
 - Support for sparse files, zvol, sparse-zvol or custom disk devices
 - Running guest or installer on a `nmdm` console or stdio
 - Dynamic allocation of nmdm devices for consoles
 - Dynamic allocation of tap devices for networking
 - Any number of virtual switches with interfaces created and bridged dynamically
 - VLAN support for virtual switches
 - NAT support for virtual switches
 - Ability to connect guests to manually configured bridges (`vm switch import myswitch bridgeX`)
 - Detailed information output for guests and virtual switches (`vm info` & `vm switch info`)
 - Multiple disk devices for a guest (Up to 3 for UEFI guests)
 - Multiple network adapters
 - PCI Passthrough
 - UTC Time can be specified for a guest
 - A `virtio-rnd` device can be enabled for a guest via the configuration file
 - All `grub-bhyve` guests that require grub commands use custom grub configuration files. These guests show a boot menu that can be accessed via the guest console.
 - Ability to snapshot/rollback/clone ZFS based guests
 - Commands to create images of ZFS based guests, then provision new guests from the image.
 - Ability to set rctl limits