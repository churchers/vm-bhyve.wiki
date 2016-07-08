Windows uses the recent UEFI support in bhyve. This requires a UEFI firmware file, and as there is currently no VGA console, we also need an unattended Windows installation ISO. UEFI guests are supported on 10.3-RELEASE and 11-CURRENT.

### Fetch the firmware, and place it in `.config` directory

    # fetch http://people.freebsd.org/~grehan/bhyve_uefi/BHYVE_UEFI_20160526.fd
    # mv BHYVE_UEFI_20151002.fd /my/vm/dir/.config/BHYVE_UEFI.fd

> Note, you can now also install the UEFI firmware using the `sysutils/uefi-edk2-bhyve` port.
> This has a few big dependencies, so I don't recommend building from ports, but the package
> should make downloading the firmware easy. (`pkg install uefi-edk2-bhyve`)
>
> If you are running vm-bhyve 1.1-p1 or later, just installing the port/package should be enough,
> as we automatically look in the correct place for the firmware. If you're using a previous
> version of vm-bhyve, you will still need to copy the firmware from `/usr/local/share/uefi-firmwares`
> to `/my/vm/dir/.config/`

### Create an unattended Windows installation file

You will need to create an unattended installation ISO which includes the `virtio-net` drivers. This requires a few packages installed, but is fairly simple to compete if the instructions are followed carefully. Instructions for this can be found at the following URL:

http://people.freebsd.org/~grehan/bhyve_uefi/windows_iso_repack.txt

Once you have the ISO file, move it to your vm-bhyve iso folder 

    # cp myisofile.iso /my/vm/dir/.iso/

### Start Installation

    # vm create -t windows mywinguest
    # vm install mywinguest myisofile.iso

Installation takes around 25 minutes. The guest will reboot twice during installation, and the third time will boot into Windows. Please note that on the third run, Windows is still installing and may take 10-15 minutes before RDP is accessible. Once installed fully, Windows will request an IP address via DHCP, and RDP access should be available.

You can see the guest rebooting by watching the logfile `/my/vm/dir/mywinguest/vm-bhyve.log`.

While Windows is running, the administration serial console (SAC) can be accessed:

    # vm console mywinguest

During installation two channels are available on the console (SetupAcc & SetupErr) which show installation progress and errors. List channels using the `ch` command, and switch between them using `Esc`+`Tab`. Once the channel you want is displayed, press `Enter` to connect to it.

Once installed, the SAC can be used to view the IP address assigned to the guest. Connect to the console and run `i` to view the interface and IP address.

On a running Windows system, it's also possible to access the full command prompt from the SAC. Once connected to the console, run `cmd` to create a command prompt channel. You can then switch to this channel and log in using administrator details.