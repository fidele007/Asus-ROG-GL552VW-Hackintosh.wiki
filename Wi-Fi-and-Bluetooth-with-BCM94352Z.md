Wi-Fi that came with ASUS ROG GL552VW won't work on macOS. I replaced mine with a `BCM94352Z` model. If you did the same, follow [this guide](https://www.tonymacx86.com/threads/broadcom-wifi-bluetooth-guide.242423/) to get Wi-Fi + Bluetooth working. In short, you need to remove all Wi-Fi/Bluetooth patches if you have any, and install the following kexts:
  * [Lilu.kext](https://github.com/acidanthera/Lilu/releases)
  * [AirportBrcmFixup.kext](https://github.com/acidanthera/AirportBrcmFixup/releases)
  * [BrcmFirmwareRepo.kext & BrcmPatchRAM2.kext](https://bitbucket.org/RehabMan/os-x-brcmpatchram/downloads/)

**Important:** The `BrcmFirmwareRepo.kext` and `BrcmPatchRAM2.kext` kexts need to be installed to `/Library/Extensions` to ensure that Bluetooth is working properly.