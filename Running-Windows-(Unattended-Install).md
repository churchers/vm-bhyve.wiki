On FreeBSD 10 you will need to create an unattended installation ISO for Windows, as there is no VGA console. Below are instructions on how to create an unattended install. Please note these instructions are now old; Most users are recommended to use the VNC support on FreeBSD 11+, and an `e1000` network adapter. This allows graphical installation using a standard install ISO.

### Fetch the firmware, and place it in `.config` directory

    # fetch http://people.freebsd.org/~grehan/bhyve_uefi/BHYVE_UEFI_20160526.fd
    # mv BHYVE_UEFI_20160526.fd /my/vm/dir/.config/BHYVE_UEFI.fd

> Note, you can now also install the UEFI firmware using the `sysutils/uefi-edk2-bhyve` port.
> This has a few big dependencies, so I don't recommend building from ports, but the package
> should make downloading the firmware easy. (`pkg install uefi-edk2-bhyve`)
>
> If you are running vm-bhyve 1.1-p3 or later, just installing the port/package should be enough,
> as we automatically look in the correct place for the firmware. If you're using a previous
> version of vm-bhyve, you will still need to copy the firmware from `/usr/local/share/uefi-firmware`
> to `/my/vm/dir/.config/`

### Create an unattended Windows installation file (Required for FreeBSD 10)

You will need to create an unattended installation ISO which includes the `virtio-net` drivers. This requires a few packages installed, but is fairly simple to compete if the instructions are followed carefully. Instructions for this can be found at the following URL:

http://people.freebsd.org/~grehan/bhyve_uefi/windows_iso_repack.txt

Once you have the ISO file, move it to your vm-bhyve iso folder 

    # cp myisofile.iso /my/vm/dir/.iso/

### Start Installation

    # vm create -t windows mywinguest

> If you are running FreeBSD 11 and want to install via the VNC console, make sure to enable graphics
> in the guest configuration after creating the guest, but before running the install command. This
> can be achieved by running `vm configure mywinguest` to open the configuration file, then adding the
> `graphics="yes"` option.  
> Additionally, if you are installing a version of Windows older than Windows 10, you need to set the
> sectorsize to 512 in the config file. `disk0_opts="sectorsize=512"`

    # vm install mywinguest myisofile.iso

> When running in graphics mode, the installer will wait for you to connect to the VNC console before
> booting the installer. You will see the state as "Locked" in `vm list` output. This is to give you 
> time to get to the "Press any key to boot from cdrom..." option if it's required.

Installation takes around 25 minutes. The guest will reboot twice during installation, and the third time will boot into Windows. Please note that on the third run, Windows is still installing and may take 10-15 minutes before RDP is accessible. Once installed fully, Windows will request an IP address via DHCP, and RDP access should be available.

You can see the guest rebooting by watching the logfile `/my/vm/dir/mywinguest/vm-bhyve.log`.

While Windows is running, the administration serial console (SAC) can be accessed:

    # vm console mywinguest

During installation two channels are available on the console (SetupAcc & SetupErr) which show installation progress and errors. List channels using the `ch` command, and switch between them using `Esc`+`Tab`. Once the channel you want is displayed, press `Enter` to connect to it.

Once installed, the SAC can be used to view the IP address assigned to the guest. Connect to the console and run `i` to view the interface and IP address.

On a running Windows system, it's also possible to access the full command prompt from the SAC. Once connected to the console, run `cmd` to create a command prompt channel. You can then switch to this channel and log in using administrator details.

### Add Network Drivers

If you are using FreeBSD 11 and performed the install via VNC using a standard Windows ISO, you may find that the network interface does not appear. This is because most versions of Windows do not contain a driver for the virtio-net interface. The easiest way to install this is to download the virtio-net driver ISO, and boot the guest with this ISO file attached:

    vm stop winguest
    vm iso http://path.to.the/virtio/installer/virtio-installer.iso
    vm install winguest virtio-installer.iso

This will start the guest in install mode, so you will need to connect to the VNC console to start booting (unless you have set `graphics_wait="no"` in the guest configuration file). As the virtio installer disc is not bootable, it will boot off the hard drive into your Windows guest. You can then install the virtio-net drivers from the cd as normal.

The alternative method is to attach the ISO as an additional AHCI device by adding the following to guest configuration.
This example uses `disk1`, assuming `disk0` is the main OS disk, and that you have no other disks configured.

    disk1_type="ahci-cd"
    disk1_dev="custom"
    disk1_name="/full/path/to/virtio-installer.iso"

### Regarding CPUs

FreeBSD 11 supports a sysctl tunable `hw.vmm.topology.cores_per_package`, which lets you define the grouping of "cpus" and "cores". For example, if you set `hw.vmm.topology.cores_per_package=4` and assign 8 "cpus" to a vm, the vm will see 2 cpus each with 4 cores. 

Note that this setting impacts all vms. However setting it to something other than the default (1) is especially useful for Windows virtualization, as most non-server versions of Windows may support only one or two cpus, but may support many cores.

`hw.vmm.topology.cores_per_package` must be set in /boot/loader.conf (and a reboot to take effect).

