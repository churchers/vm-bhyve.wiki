### Version 0.10 (Completed)

Completely re-written the `grub-bhyve` support. Users have full control over the boot and install commands passed to the loader, using `grub_installX` and `grub_runX` options.

### Version 0.11 (Completed)

Updated `grub-bhyve` support so we now use automatic `grub.cfg` files located on the host, and no longer pass boot commands directly to the loader. This provides the following benefits

 - [ ] The loader always runs on the guest console, so if the guest does not boot, users can access the loader using the `vm console` command.
 - [ ] If a user reboots a guest from the console, the loader will appear and the user has the option to either boot the default option (which will boot automatically), or access the grub command line.
 - [ ] In previous versions, `grub-bhyve` could hang and use 100% cpu if the boot commands were incorrect. This should no longer happen.
 - [ ] The `boot` command is no longer required for install or boot, simplifying the configuration file.

### Version 0.12 (Completed)

 - [ ] Added support for rctl limits

### Version 0.12.5 (Completed)

 - [ ] Defaulted to partition 1 for grub guests, which means the partition option no longer needs to be specified in configuration if partition 1 is correct (which it is in most cases).
 - [ ] Added `-f` foreground option which allows guest (and installer) to be run in the foreground. This has proved very useful for installs, removing the need to connect to the console after running the `vm install` command.

### Version 1.0

The current plan is for the existing codebase (as of 0.12.5) to become v1.0 once I've had a few weeks to make sure there are no obvious bugs. I am happy with the current feature set. Various versions of FreeBSD/Linux/NetBSD/OpenBSD/Windows have all been tested and appear to work fine. I've tried setting 5 various guests to start on host boot, which started without issue.

As of 15th Apr, the current code has been promoted to 1.0-beta. I plan to leave it in this state for a week or two, with any changes just incrementing the revision/build number (which is now a separate integer number). After that I will move to 1.0 and submit a port update. Any functionality changes will now be 1.1 and will likely stay GitHub only for the time being. I would rather not send constant port updates to FreeBSD; Users wanting the latest and greatest can download from GitHub, anyone else can get a stable 1.0 from ports.

This version has now been branched to 1-0.stable. Ports will be updated with this version once I'm happy to take it out of beta. The version number has been simplified to just 1.0, with an additional build number. If any fixes are needed, they will be done on this branch, and if required, updated in ports with a 1.0-pX version number.

### Version 1.1

Version 1.1 has been started in GitHub master, with the current main changes being the following:

 - [ ] Addition of "datastore" concept and `vm datastore` command set. This allows us to create multiple locations to store virtual machines. Guests can be created on a specific datastore, and we look in all locations when trying to find a guest specified by the user.
 - [ ] Moved "global" configuration into `$vm_dir/.config/system.conf`. For a short while we had both a `switch` and `datastore` configuration file. These are now combined, and we have new `__config` functions that load and access this file, so we don't have to continually resort to `sysrc`.
 - [ ] Removal of `guest` configuration setting. Users will need to make sure they have either `loader="grub"` or `loader="bhyveload"` specified for any guests that need it.

### Future Plans

 - [ ] <del>The most imminent plans will be for the inclusion of UEFI graphics support when that arrives in bhyve. This should  allow access to the vga console for UEFI guests such as Windows.</del>

UEFI graphics with VNC is now supported in the latest 1.1 code.

 - [ ] <del>Unfortunately using `grub-bhyve` via the current method doesn't look like a viable solution in the long term. A user who has access to the guest console can reboot to the loader, and then browse the host file system. UEFI still seems to be the end goal for running guests in a real environment where secure separation between the host & guest in required.</del>

Both bhyveload & grub are fully supported and can continue to be used for FreeBSD or grub based guests. However, with the new UEFI graphics support, the majority of operating systems that support UEFI can be booted and installed fully in UEFI mode, using the VNC console. Users have the ability to choose between the old loader method (which may boot faster), or UEFI which provides remote console access.