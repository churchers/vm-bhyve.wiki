Here shows some tips when running bhyve VMs.

1. choose zvol when using ahci-hd controller.
zvol support trim, when storage support trim, ahci-hd controller will provide trim ability to guests. your vm disk will using less space when deleting files. 