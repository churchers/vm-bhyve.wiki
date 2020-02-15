OmniOS developmented is continued as OmniOSce with support from the OmniOS
Community and Foundation. There is no need to modify the installation medium
anymore, which was required by an older OmniOS release (checkout older revisions
of this page).

## Download the latest release

Stable releases come out approximately every six months and are supported for a
year after release. It's recommended to checkout the official [OmniOSce download
page](https://omniosce.org/download.html).

```
vm iso https://downloads.omniosce.org/media/stable/omniosce-r151028b.iso
```

## Start the installation

```
vm create omniosce
```

It is required to use the `uefi-csm` loader and modify the `start_slot` and
`install_slot`. OmniOSce also supports the `virtio-net` driver, which provides
much better performance than the `e1000` one:

```
loader="uefi-csm"

install_slot=3
start_slot=4

network0_type="virtio-net"
```

Start the installation, and follow the instructions based on the installer or on
the [OmniOSce installation walk-through](https://omniosce.org/setup/freshinstall.html).

```
vm install omniosce omniosce-r151028b.iso
```

Connect to the serial console to follow the installation walk-through:

```
vm console omniosce
```

## Fix for "internal error: Argument out of domain"
When installing OmniOS with a disk image backed by a file i get
the following error (February 2020):
```
Creating root pool with: zpool create -f rpool   c1t0d0
internal error: Argument out of domain
```

To fix this issue, i need to create the pool with a different `ashift` argument:

  - select `3  Shell (for manual rpool creation)`
  - create the pool: `zpool create -o ashift=12 rpool  c1t0d0`
  - back to the install menu: `exit`
  - proceed the installation `2  Install OmniOS straight on to a preconfigured rpool`

[illumos bug tracker](https://www.illumos.org/issues/12237)

[pending fix](https://code.illumos.org/c/illumos-gate/+/347/1/usr/src/lib/libzfs/common/libzfs_pool.c)

## Configure serial console in OmniOSce

The OmniOSce loader need to be configured to provide serial console output.
Otherwise you will not be able to access the console via bhyve. Also the
UEFI-CSM firmware doens't work well with VNC and the OmniOSce loader. So it's
required to change the following config in OmniOSce:

The last installer step allow you to get a shell prompt to customize your
installation, use this menu entry: **Shell (for post-install ops on /mnt**.

![OmniOSce installer postmenu](https://omniosce.org/assets/images/install/r26/postmenu.png?raw=true)

The first line configures loader to use the serial console only and the remaining
commands change the default OS console to ttya.

```
echo -h > /mnt/boot/config
```

```
cat << EOM > /mnt/boot/conf.d/serial
console="ttya,text"
os_console="ttya"
ttya-mode="115200,8,n,1,-"
EOM
```
