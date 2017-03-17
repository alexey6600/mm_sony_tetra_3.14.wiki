**tetra 3.14.51**

     Defconfig changes (turn off some previous changes)
     Removed Linaro optimizations in Makefile

**tetra 3.14.50**

     Defconfig changes (turn off unnecessary stuffs)
     Linaro optimizations in Makefile

**tetra 3.14.49**

     Update LZ4 compressor module to a version based on LZ4 v1.7.3
     Switch to crypto compress API for ZRam

**tetra 3.14.48**

     Change Zram compression from LZ4HC to LZ4
     Some bugs fixed
     Linaro-6.3.1-2017.02     

**tetra 3.14.47**

     Backport zram and zsmalloc from 3.15 kernel

**tetra 3.14.46**

     Updated to Linux 3.10.105

**tetra 3.14.45**

     Updated zram and zsmalloc
     Updated interactive governor
     Defconfig cleanup


**tetra 3.14.42 for M1D64T**

     Updated with android-wear-6.0.1_r0.99 release
     Updated ramdisk from M1D64T


**tetra 3.14.41 for M1D63X**

     Removed unnecessary drivers (a lot of them)
     Increased speed of memory related operations
     Changes in defconfig to improve overall speed
     Linux 3.10.104 (latest for now)
     Makefile optimizations
     Swap subsystem improvements
     Linaro 6.2.1 (latest for now)


**tetra 3.14.33 for M1D63X**

     ZRam subsystem improvements
     Decrease kernel size and debugging
     Fixed ZRam swap size


**tetra 3.14.32 for M1D63X**

     New method of ZRam compression- lz4hc
     ZRam subsystem improvements
     Interactive governor tweaks
     Defconfig changes- decrease kernel size


**tetra 3.14.31 for M1D63X**

     Increase ZRam swap size even more
     Defconfig changes- disabled more bugging stuff


**tetra 3.14.30 (M1D63X/M1D63G-UserDebug)**

     Turn on some BCM performance stuff
     Defconfig changes- removed some unused drivers to decrease kernel size
     Disabled KSM due to poor efficiency
     Increase ZRam swap size


**tetra 3.14.27 (M1D63M/M1D63G-UserDebug)**

     Add support for kernel mode NEON
     Memory related optimization
     Revert zen scheduler to reduce overload on eMMC and CPU 


**tetra 3.14.27 (M1D63M/M1D63G-UserDebug)**

     Linux 3.10.103
     Optimize ZEN scheduler


**tetra 3.14.24 (M1D63M/M1D63G-UserDebug)**

     Added KSM with deffered timers and improvements
     Added ZEN scheduler  and set as default (thanks to @scafroglia93)
     Disabled CRC check (thanks to @scafroglia93)


**tetra 3.14.22 (M1D63M/M1D63G-UserDebug)**

     Updated with AOSP sources android-wear-6.0.1_r0.68
     Swap subsystem improvements


**tetra 3.14.21 (M1D63M/M1D63G-UserDebug)**

     Linux 3.10.21
     Compiled with latest Linaro-5.3.1-2016.05


**tetra 3.14.20 (M1D63M)**

     M1D63G-UserDebug 3.14.20 rebuild for M1D63M


**tetra 3.14.20 (M1D63G-UserDebug)**

     M1D63G-UserDebug rebuild
     Updated with AOSP sources android-wear-6.0.1_r0.58
     Minor updates


**tetra 3.14.19 (M1D63G-UserDebug)**

     M1D63G-UserDebug rebuild
     Updated with AOSP sources android-wear-6.0.1_r0.38
     Minor updates


**tetra 3.14.17 (M1D63G)**

     M1D63G rebuild
     Optimize swap subsystem
     Minor updates


**tetra 3.14.16 (MWD49B)**

     MWD49B rebuild
     UKSM removed


**tetra 3.14.15 (MEC24H)**

     Disabled modules
     Disabled some debugging


**tetra 3.14.14**

     Linux kernel updated to 3.10.22
     Minor updates


**tetra 3.14.12**

     Increased swap
     Tune android lmk to work with swap enabled


**tetra 3.14.11**

     UKSM added
     Set swap size back to stock


**tetra 3.14.10**

     Improved memory-related operations
     Revert previous lmk patch


**tetra 3.14.9**

     Disabled lot of unnecessary debugging
     Minor optimizations for power saving


**tetra 3.14.8**

     Increased ZRAM swap size
     Tune android lmk to work with swap enabled
     Minor optimizations


**tetra 3.14.7**

     Changed mount options
     Disable unused modules


**tetra 3.14.6**

     LZ4 patches
     Minor updates


**tetra 3.14.5**

     Add lz4 kernel compression
     Disabled unused governors
     Disabled HIGHMEM


**tetra 3.14.4**

     Same as 3.14.3 but with 2 active cores


**tetra 3.14.3**

     ZRAM subsystem updated to use multistream and LZ4
     Add LZ4 compression for ZRAM
     Disabled NFS
     Powersaving tweaks


**tetra 3.14.2**

     Add LZ4 compression libs
     FIOPS scheduler


**tetra 3.14.1**

     Initial build from latest AOSP sources
     Unlocked all 4 cores