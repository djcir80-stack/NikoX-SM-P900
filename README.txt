NikoX SM-P900/v1awifi experimental S Pen fix (stock 1.9 GHz)
Tested only on Samsung Galaxy Note Pro 12.2 Wi-Fi SM-P900 with e-4.5.1-t-20261214-UNOFFICIAL-v1awifi.zip (Android 13). Do not use on any other model/build. Back up BOOT in recovery first. This is a review/testing release, not an official update. No overclock.

Source base (GPLv2): https://github.com/salih4187/android_kernel_samsung_exynos5420/tree/b1d136ecfd81ff7d04696d235b4b2aace8920856
Source archive: https://github.com/salih4187/android_kernel_samsung_exynos5420/archive/b1d136ecfd81ff7d04696d235b4b2aace8920856.zip
Apply both supplied patches with patch -p1 from the source root, copy NikoX-P900-Stock19-SPen-I2C.config to .config, use ARM GCC 4.9 (AOSP nougat toolchain commit 0390252b6bcc6217966ade31d07f8b12f6f78f89), then make ARCH=arm CROSS_COMPILE=arm-linux-androideabi- -j14 zImage. The boot image preserves the stock ROM ramdisk and header, only replacing the kernel. 
BOOT SHA256: f60068f019e7642b69a1c5201ce2cfef707b75f4740ee9879c900392ca4a7ad6.
Original matching ROM boot.img SHA256: 904af3ecbbf8a0a0df325e9c15904edf0db29f8df6cb82aa4c73c26b63dfdef6.
Initial tests: 21 pen presses/releases, hover and side switch events, handwriting in xnotes. No crash observed in this initial session. Long-term and broader I2C testing still needed. The LCD sync patch alone did not resolve the freeze.
