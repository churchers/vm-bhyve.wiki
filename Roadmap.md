### Version 1.0

The current plan is for the existing codebase (as of 0.12.5) to become v1.0 once I've had a few weeks to make sure there are no obvious bugs. I am happy with the current feature set. Various versions of FreeBSD/Linux/NetBSD/OpenBSD/Windows have all been tested and appear to work fine. I've tried setting 5 various guests to start on host boot, which started without issue.

`grub-bhyve` now runs on the guest console always (directly on stdio if using foreground mode) and looks to be a vast improvement on previous methods.

Foreground mode has also proved to be very useful for installs, as you get direct access to the bootloaded for bhyveload/grubbhyve guests, and do not need to bother connecting to the guest console separately.

### Future Plans

 - The most imminent plans will be for the inclusion of UEFI graphics support when that arrives in bhyve. This should  allow access to the vga console for UEFI guests such as Windows.

 - Unfortunately using `grub-bhyve` via the current method doesn't look like a viable solution in the long term. A user who has access to the guest console can reboot to the loader, and then browse the host file system. UEFI still seems to be the end goal for running guests in a real environment where secure separation between the host & guest in required.