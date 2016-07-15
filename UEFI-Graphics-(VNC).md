As of 27th May, bhyve UEFI now supports a frame buffer device which is accessible using VNC.

#### Update vm-bhyve
Make sure you are running at least vm-bhyve 1.1

#### Update Bhyve (Not required on FreeBSD 11)
Download the latest bhyve code and rebuild the bhyve executable. You'll want a reasonably up to date system and src tree.
This builds very quickly and easily.
````
svn co http://svn.freebsd.org/base/projects/bhyve_graphics path/to/dir
cd path/to/dir
make BHYVE_SYSDIR=/usr/src -m /usr/src/share/mk
```
You should now be able to backup and replace the original `/usr/sbin/bhyve` executable.

#### Get the latest UEFI firmware
Download the latest UEFI firmware from @grehan, and overwrite the original UEFI firmware that `vm-bhyve` uses.
````
fetch https://people.freebsd.org/~grehan/bhyve_uefi/BHYVE_UEFI_20160526.fd
mv BHYVE_UEFI_20160526.fd /my/vm/path/.config/BHYVE_UEFI.fd
```

> Note, you can now also install the UEFI firmware using the `sysutils/uefi-edk2-bhyve` port.
> This has a few big dependencies, so I don't recommend building from ports, but the package
> should make downloading the firmware easy. (`pkg install uefi-edk2-bhyve`)
>
> If you are running vm-bhyve 1.1-p3 or later, just installing the port/package should be enough,
> as we automatically look in the correct place for the firmware. If you're using a previous
> version of vm-bhyve, you will still need to copy the firmware from `/usr/local/share/uefi-firmwares`
> to `/my/vm/dir/.config/`

#### Update guest configuration
This has been tested with a Windows virtual machine that was already using the previous UEFI firmware.
The following option needs to be added to the configuration file.
```
graphics="yes"
```
On starting the guest, an 800x600 frame buffer device should be added to the guest. We try to dynamically assign an available port for the vnc server to listen on. You can see the port assigned in `vm list` output (or in `vm info guest` under console-ports).

#### Additional configuration options
By default a PS2 mouse is created in the guest. This is the only supported mouse for older versions of Windows/FreeBSD. Newer versions support the XHCI mouse which works much better. The improved mouse can be enabled by adding the following config:
```
xhci_mouse="yes"
```

If you want VNC to listen on a specific host IP address, specify the following option:
```
graphics_listen="1.2.3.4"
```

You can also choose a port other than 5900. Obviously if you have multiple guests, a different port number will need to be used for each. If not specified we automatically pick a port that is available, starting at 5900.
```
graphics_port="5901"
```

By default the screen resolution is set to `800x600`. To specify a different resolution, use the following option
```
graphics_res="1600x900"
```
Please note, only the following resolutions are supported at the moment:
```
1920 x 1200
1920 x 1080
1600 x 1200
1600 x 900
1280 x 1024
1280 x 720
1024 x 768
800 x 600
640 x 480
```

The following option will cause bhyve to pause boot until a client connects to the VNC session. This can be useful for guest installs when a key needs to be pressed early in the boot process. By default vm-bhyve the is set to `auto`, which causes vm-bhyve to wait on the first boot when run in install mode.
```
graphics_wait="yes"
```