Radxa 3W overlay
Enable MAX98357A playback + INMP441 capture on I2S3-M0
GPIO3_A7", "GPIO3_A3", "GPIO3_A4", "GPIO3_A5", "GPIO3_A6", "i2s3_2ch


Compile with:
cpp -x assembler-with-cpp -nostdinc   -I /usr/src/linux-headers-$(uname -r)/include   -I /usr/src/linux-headers-$(uname -r)/arch/arm64/boot/dts   -I /usr/src/linux-headers-$(uname -r)/arch/arm64/boot/dts/rockchip   -I /usr/src/linux-headers-$(uname -r)/include/dt-bindings   -undef -D__DTS__   ~/max98357a-i2s3-m0-overlay.dts > /tmp/i2s_audio.pp.dts

Deploy with:
dtc -@ -I dts -O dtb -o ~/max98357a-i2s3-m0.dtbo /tmp/i2s_audio.pp.dts

Must be enabled in with"rsetup" or included in overlay configuration.
