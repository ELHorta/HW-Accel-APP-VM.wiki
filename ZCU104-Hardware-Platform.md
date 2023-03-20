The ZCU104 hardware design must be modified to host the accelerators created by the Vitis tool.

It is necessary to create a design that implements a partially reconfigurable area inside the FPGA and the required interfaces to communicate with the microprocessor. 

Use this Xilinx Tutorial to generate the implementation files:

[Xilinx ZCU104 Platform Creation](https://xilinx.github.io/Vitis-Tutorials/2022-1/build/html/docs/Vitis_Platform_Creation/Design_Tutorials/02-Edge-AI-ZCU104/README.html)

After running Steps 1 and 2 of the Xilinx Tutorial, the files needed will be available. 

These files must be copied following this folder structure:

```
/boot/firmware/xlxn-config/pac/hwconfig 
                                     |---- cfg1 ---- manifest.yaml
                                             |-- zcu104 ---- 
                                                    |-- bootgen.bif
                                                    |-- system.dtb
                                                    |-- system.bit
                                                    |-- pmufw.elf
                                                    |-- fsbl.elf
                                                    └-- bl31.elf
```         

If you don't need to customize the hardware platform, a set o files ready to be used can be found here:

[ZCU104 Platform Files](https://drive.google.com/drive/folders/15MmE8C17n_ZY8ACJh5jjW4K7eWNIAx8c?usp=share_link)


After copying these files, the xlxn-config snap toll is necessary to load the hardware platform created by the Xilinx Tutorial.

To install this tool, just run:

```
sudo snap install xlnx-config --classic
```


**Platform Deployment (SNAP)**

This command verifies if the hardware platform is available for deployment:

```
xlnx-config -q
```

If everything is ok, it will show this message:

```
PAC configurations present in the system:

| PAC Cfg                       |Act| zcu104 Assets Directory
---------------------------------------------------------------------------------------------------------------
| zcu104-platform-cfg1             |   | /boot/firmware/xlnx-config/test_pac/hwconfig/cfg1/zcu104
---------------------------------------------------------------------------------------------------------------

* No configuration is currently activated *
```

