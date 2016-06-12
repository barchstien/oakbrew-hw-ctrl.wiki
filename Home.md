Welcome to the oakbrew-hw-ctrl wiki!

TODO :
 - enable SPI, I2C, I2S and compatible PCM512X driver (IQAudio)
```bash
#add to /boot/config.txt
dtparam=spi=on
dtparam=i2c_arm=on
dtparam=i2s=on
dtoverlay=iqaudio-dacplus
```
```bash
#add to /etc/modules-load.d/raspberrypi.conf
snd-bcm2835
i2c-dev
i2c-bcm2708
```
 - alsa
```bash
pacman -S alsa-lib alsa-tools alsa-utils
```
