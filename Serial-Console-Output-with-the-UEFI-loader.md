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

## Ubuntu 22.04 LTS

Create a file _/etc/default/grub.d/99-bhyve.cfg_ with the following content:
```
GRUB_CMDLINE_LINUX="console=tty1 console=ttyS0,115200"
GRUB_TERMINAL="console serial"
GRUB_SERIAL_COMMAND="serial --speed=115200"
```
Now run `sudo update-grub` to activate the new settings. After the next reboot, `vm console <guest>` should output the console content.

## CentOS 7

Following the [sample template](https://github.com/churchers/vm-bhyve/blob/master/sample-templates/centos7.conf) and [Red Hat's official documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-working_with_the_grub_2_boot_loader), open `/etc/default/grub` and update with the following content:
```
GRUB_CMDLINE_LINUX_DEFAULT=""
# Retain previous value (...) add add console config"
GRUB_CMDLINE_LINUX="... console=tty0 console=ttyS0,115200n8"

GRUB_TERMINAL_OUTPUT="serial console"
GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"
```
Now run `grub2-mkconfig -o /boot/efi/EFI/centos/grub.cfg` to activate the new settings. After the next reboot, `vm console <guest>` should output the console content.

## AlmaLinux 8

Following the [sample template](https://github.com/churchers/vm-bhyve/pull/387) and [Red Hat's official documentation](https://access.redhat.com/articles/7212#config8), perform the following commands as root:
```
kernelopts=$(grub2-editenv - list | grep kernelopts)
grub2-editenv - set "$kernelopts console=tty0 console=ttyS0,115200"
```
Note: If you are desperate and cannot type in a pipe symbol (`|`) through VNC, type `Alt+124`. See [here](https://www.david-scherfgen.de/loesung-pipe-symbol-in-vnc-tippen/) for reference.

After the next reboot, `vm console <guest>` should output the console content.