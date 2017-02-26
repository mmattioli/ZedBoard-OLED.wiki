# Vivado and VCS
The Vivado toolchain with VCS can be very cumbersome and while Xilinx has [recommendations][Xilinx revision control slides] on how to structure Vivado projects for use with VCS there does not seem to be a widely-adopted standard or best practice. In the spirit of simplicity and clarity, **the following method is used to build this project:**

1. Clone the repository
2. Open Vivado and use the Tcl console to change the current directory to `ZedBoard-OLED/vivado/`
3. Run `source project.tcl` from the Tcl console

# Directory structure

|Directory name|Description|File types|Notes|
|---|---|---|---|
|`coefficients`|Coefficient files for IP cores|`.coe`||
|`constraints`|Constraint files|`.xdc`||
|`ip`|IP cores|`.xci`|Only the `.xci` files are versioned|
|`rtl`|RTL sources|`.vhd`||
|**`vivado`**|**Vivado project**|`.tcl`|Only the `.tcl` scripts used to build the project from VCS are versioned|

[Xilinx revision control slides]: https://github.com/Xilinx/revCtrl/blob/master/doc/versionControl.pptx