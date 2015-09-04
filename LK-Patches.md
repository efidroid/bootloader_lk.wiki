**Generic patches**
* _makefile: fix overwriting BOOTLOADER_OUT_

  this fixes a bug in Qualcomm's code which prevents changing the build directory

* _dev: keys: add key queue_

  this adds a input queue for reporting user input to UEFI

* _add dtstc_

  this allows the UEFIApi to check for new user input

* _allow to include external makefile_

  this allows the EFIDroid build system to include it's own makefile

* _allow to externally set MEMBASE and MEMSIZE_

  this allows the EFIDroid build system to overwrite LK's address range

* _add patches for disabling code which would be unsafe during UEFI runtime_

  this disables code that should not be used during UEFI runtime so you'll see compilation errors when using such functions


**MSM8960 Example**
* _platform: msm_shared: debug: allow to wait for uart input_

  this fixes a bug in Qualcomm's code which prevents waiting for UART input

* _platform: msm_shared: mmc: add mmc_get_capacity_

  this is needed by the UEFIApi to report the correct MMC capacity
  
* _always put framebuffer behind LK_

  by default the framebuffer gets initialized at a hardcoded address. this prevents address range overlapping

* _register event polling source and disable threading in UEFI mode_

  this removes this driver's references to unsafe code and registers a key event source for this driver

* _target: msm8960: implement uefiapi_

  this is the target specific UEFIApi implementation

