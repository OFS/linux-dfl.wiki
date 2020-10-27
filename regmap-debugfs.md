The DFL driver makes extensive use regmap framework in the linux kernel.  The following are some examples of regmaps used by DFL drivers:
* The regmap to interface to the [SPI-Altera SPI master controller driver](https://github.com/OPAE/linux-dfl/blob/fpga-ofs-dev/drivers/fpga/dfl-spi-altera.c) 
* The regmap to interface to the [Stratix10 High Speed Serial Interface](https://github.com/OPAE/linux-dfl/tree/fpga-ofs-dev/drivers/net/ethernet/intel/s10hssi.c)
* The regmap to interface to the registers in the [Intel Max10 BMC](https://github.com/OPAE/linux-dfl/blob/fpga-ofs-dev/drivers/mfd/intel-m10-bmc.c)


