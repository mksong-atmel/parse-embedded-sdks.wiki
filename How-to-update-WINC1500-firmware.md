# Mismatch firmware version

SAMD21 App driver version should match WINC1500 firmware one.
If not, you should get an error as below.

![](https://github.com/mksong-atmel/parse-embedded-sdks/blob/master/samd21/images/MismatchFirmwareVersion.jpg)

Now, two samples of the SAMD21 use 19.2.1 version. So WINC1500 firmware must use 19.2.1 version.

# Version 19.2.1

Execute samd21_xplained_pro_firmware_update.bat file in the following folder.

samd21\firmwares\19.2.1\WINC1500_FIRMWARE_UPDATE_PROJECT\WINC1500_FIRMWARE_UPDATE_PROJECT\src