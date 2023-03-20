The ZCU104 hardware design must be modified to host the accelerators created by the Vitis tool.

It is necessary to create a design that implements a partially reconfigurable area inside the FPGA and the required interfaces to communicate with the microprocessor. 

Use this Xilinx Tutorial to generate the implementation files:

[Xilinx ZCU104 Platform Creation](https://xilinx.github.io/Vitis-Tutorials/2022-1/build/html/docs/Vitis_Platform_Creation/Design_Tutorials/02-Edge-AI-ZCU104/README.html)

After running Steps 1 and 2 of the Xilinx Tutorial, to activate the hardware platform, the 
Platform Deployment (SNAP)



[ZCU104 Platform Files](https://drive.google.com/drive/folders/15MmE8C17n_ZY8ACJh5jjW4K7eWNIAx8c?usp=share_link)


/boot/firmware/xlxn-config/pac/hwconfig 
                                     |---- cfg1 ---- manifest.yaml
                                             |-- zcu104 ---- 
                                                    |-- bootgen.bif
                                                    |-- [dpu.xclbin]
                                                    |-- <fsbl>
                                                    |-- <bitstream>
                                                    |   .
                                                    |   .
                                                    └-- <other_boot_assets>
         