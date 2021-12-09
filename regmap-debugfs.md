The DFL driver makes extensive use of the regmap framework in the linux kernel.  The following are some examples of regmaps used by DFL drivers:

* [SPI-Altera SPI master controller driver](https://github.com/OPAE/linux-dfl/blob/fpga-ofs-dev/drivers/spi/spi-altera-dfl.c) 
* [Stratix10 High Speed Serial Interface](https://github.com/OPAE/linux-dfl/tree/fpga-ofs-dev/drivers/net/ethernet/intel/s10hssi.c)
* [Intel Max10 BMC](https://github.com/OPAE/linux-dfl/blob/fpga-ofs-dev/drivers/mfd/intel-m10-bmc-spi.c)

If the kernel is configured with CONFIG_DEBUG_FS enabled, a directory under /sys/kernel/debug/regmap will be created for each suitably configured regmap object that is created in the kernel.  The created directory will have the following file entries:

* name - the driver name associated with the regmap
* range - the valid register ranges of the regmap
* registers - the file used to read and write the actual registers associated with the regmap
* access - an encoding of the various access permissions to each register

At a minimum, a regmap created in the kernel must have a non-zero [max_register field in its configuration](https://github.com/OPAE/linux-dfl/blob/fpga-ofs-dev/drivers/spi/spi-altera-dfl.c#L101).  Additionally [access tables](https://github.com/OPAE/linux-dfl/blob/45035a9ae1c102b48b8d62ee975f753ed8395cac/drivers/net/ethernet/intel/s10hssi.c#L453) can be provided to give a more detailed description of the regmap.

By default, the registers are read only, and one can read all the registers in the regmap by simply cat'ng the registers file.  However, cat'ng the registers file of a very large or very slow regmap can take a long time (e.g. cat'ng the Intel Max10 BMC regmap can take an hour).  The [regmap_debugfs](https://github.com/OPAE/opae-sdk/blob/master/python/opae.admin/opae/admin/tools/regmap_debugfs.py) python module can be used to more precisely and programmatically interact with large regmaps by providing API to read and write individual registers in a regmap.

Giving write access to regmaps via debugfs is considered somewhat dangerous.  Therefore one must manually enable writing from debugfs by actually editing [regmap-debugfs.c](https://github.com/OPAE/linux-dfl/blob/45035a9ae1c102b48b8d62ee975f753ed8395cac/drivers/base/regmap/regmap-debugfs.c#L294).  The kernel in the fpga-ofs-dev branch has this change enabled.  This change is intended for development and hardware bring up only.  You can enable write support for debugfs in your kernel source by including [this patch](https://github.com/OPAE/linux-dfl/commit/2e64672c665ba3a8478944cd178388ca93034390).

The full functionality described above supporting 3 different regmaps in the kernel was introduced in [fpga-upstream-dev-5.9-rc1](https://github.com/OPAE/linux-dfl/tree/fpga-upstream-dev-5.9-rc1) branch.  Debugfs support for the Intel Max10 BMC regmap is also available in the [fpga-ofs-dev-5.7.0](https://github.com/OPAE/linux-dfl/tree/fpga-ofs-dev-5.7.0) and [fpga-ofs-dev-5.8.0](https://github.com/OPAE/linux-dfl/tree/fpga-ofs-dev-5.8.0) branches.  







