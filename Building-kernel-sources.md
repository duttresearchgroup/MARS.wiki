# nvidia platforms
Linux sources for nVidia can be found on nvidia website (https://developer.nvidia.com/embedded/linux-tegra).
Please download the L4T Driver Package (BSP) Sources corresponding the L4T flashed on the board. 
Extract the kernel source and run the following commands before building the MARS kernel module:

`make tegra_defconfig ARCH=arm64`

`make modules_prepare ARCH=arm64`