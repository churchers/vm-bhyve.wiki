If you using `loader="grub"`, the required command get automatically injected for correct serial output. Unfortunatly, modern Linux distributions like Ubuntu 20.20 LTS are requiring UEFI to boot properly without modification of the upstream image. To enable proper output, we have to alter the grub configuration in the guest.

## Ubuntu 20.20 LTS

Create a file _/etc/default/grub.d/99-bhyve.cfg_ with the following content:
```
GRUB_CMDLINE_LINUX_DEFAULT=""
GRUB_CMDLINE_LINUX="console=tty0 console=ttyS0,115200n8"

GRUB_TERMINAL="serial console"
GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"
```
Now run `update-grub` to activate the new settings. After the next reboot, `vm console <guest>` should output the console content.