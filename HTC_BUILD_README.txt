defconfig file: a32e_defconfig

Download:
=========
Download the corresponding official android toolchain:

linux-x86:
git clone https://android.googlesource.com/platform/prebuilts/gcc/darwin-x86/arm/arm-eabi-4.7 for 4.7
git clone https://android.googlesource.com/platform/prebuilts/gcc/darwin-x86/arm/arm-eabi-4.8 for 4.8

darwin-x86:
git clone https://android.googlesource.com/platform/prebuilts/gcc/darwin-x86/aarch64/aarch64-linux-android-4.8

Build the kernel:
=================
set the following environment variables:

export ARCH=arm
export CROSS_COMPILE=<path-to-toolchain>/aarch64-linux-android-

make a32e_defconfig
make

Output Binary Files:
====================
After the build process is finished, the kernel image is located at: arch/$ARCH/boot/Image

For additional information:
=========================== 
http://htcdev.com
