Follow [this guide](https://www.tonymacx86.com/threads/guide-patching-laptop-dsdt-ssdts.152573/) to extract all ACPI files so that they can be edited.

## DSDT

Common patches:

* \[bat\] ASUS G75VW
* \[sys\] Fix _WAK Arg0 v2
* \[sys\] HPET Fix
* \[sys\] SMBUS Fix
* \[sys\] IRQ Fix
* \[sys\] RTC Fix
* \[sys\] OS Check Fix Windows 8
* \[sys\] Fix Mutex with non-zero SyncLevel
* \[usb\] 7-series/8-series USB
* \[usb\] USB3_PRW 0x6D Skylake (instant wake)
* \[sys\] Skylake LPC

Specific patches which are needed for [AsusNBFnKeys](https://osxlatitude.com/forums/topic/1968-fn-hotkey-and-als-sensor-driver-for-asus-notebooks/) kext

* KeyboardBacklight16:

```txt
# Patch by EMlyDinEsH (www.osxlatitude.com)
# Enables 16 keyboard backlight levels control to work using my kexts AsusNBFnKeys and Smart Touchpad
# This patch meant for the notebooks up to Ivy Bridge.

# Insert backlight auto off control sync field for Smart Touchpad and Asus Fn Keys driver
into device label ATKD code_regex Name\s\(BOFF,\sZero\) remove_matched;
into device label ATKD insert begin Name (BOFF, Zero) end;

# Insert method SKBL for setting keyboard backlight level
into method label SKBL parent_label ATKD remove_entry;
into Device label ATKD insert begin
Method (SKBL, 1, NotSerialized)\n
            {\n
                If (Or (LEqual (Arg0, 0xED), LEqual (Arg0, 0xFD)))\n
                {\n
                    If (And (LEqual (Arg0, 0xED), LEqual (BOFF, 0xEA)))\n
                    {\n
                        Store (Zero, Local0)\n
                        Store (Arg0, BOFF)\n
                    }\n
                    Else\n
                    {\n
                        If (And (LEqual (Arg0, 0xFD), LEqual (BOFF, 0xFA)))\n
                        {\n
                            Store (Zero, Local0)\n
                            Store (Arg0, BOFF)\n
                        }\n
                        Else\n
                        {\n
                            Return (BOFF)\n
                        }\n
                    }\n
                }\n
                Else\n
                {\n
                    If (Or (LEqual (Arg0, 0xEA), LEqual (Arg0, 0xFA)))\n
                    {\n
                        Store (KBLV, Local0)\n
                        Store (Arg0, BOFF)\n
                    }\n
                    Else\n
                    {\n
                        Store (Arg0, Local0)\n
                        Store (Arg0, KBLV)\n
                    }\n
                }\n

                Store (DerefOf (Index (KBPW, Local0)), Local1)\n
                ^^PCI0.LPCB.EC0.WRAM (0x044B, Local1)\n
                Return (Local0)\n
            }\n
end;

# Insert keyboard backlight 16 levels buffer
into device label ATKD code_regex Name\s\(KBPW,\sBuffer\s\(0x10\)\s*\n\s*\{\s*\/\*\s0000\s\*\/\s*0x00,\s0x11,\s0x22,\s0x33,\s0x44,\s0x55,\s0x66,\s0x77,\s*\/\*\s0008\s\*\/\s*\s0x88,\s0x99,\s0xAA,\s0xBB,\s0xCC,\s0xDD,\s0xEE,\s0xFF\s*\}\) remove_matched;
into device label ATKD insert begin
Name (KBPW, Buffer (0x10)\n
  {\n
      0x00, 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88, 0x99, 0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF\n
  })
end;

#into device label ATKD code_regex Name\s\(PWKB,\sBuffer\s\(0x04\)\s*\n\s*\{\s*0x00,\s0x55,\s0xAA,\s0xFF\s*\}\) remove_matched
#into device label ATKD insert begin
#Name (PWKB, Buffer (0x10)\n
#   {\n
#      0x00, 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88, 0x99, 0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF\n
#   })
#end;

# Insert method GKBL for reading keyboard backlight level
into method label GKBL parent_label ATKD remove_entry;
into Device label ATKD insert begin
Method (GKBL, 1, NotSerialized)\n
            {\n
              If (LEqual (Arg0, 0xFF))\n
                {\n
                    Return (BOFF)\n
                }\n

                Return (KBLV)\n
            }\n
end;
```

* Fn Backlit Brightness Keys Patch:

```txt
# Patch by EMlyDinEsH (OSXLatitude)
# Enables Fn brightness keys to work with my kext AsusNBFnKeys

# Replacing method _Q0E with code for Brightness down key to work
into Method label _Q0E replace_content begin
            If (ATKP)\n
                {\n
                  ^^^^ATKD.IANE (0x20)\n
                }
end;

# Replacing method _Q0F with code for Brightness up key to work
into Method label _Q0F replace_content begin
            If (ATKP)\n
                {\n
                  ^^^^ATKD.IANE (0x10)\n
                }
end;
```

### Disabling discrete graphics card

It's a good idea to disable the NVIDIA discrete graphics card since it is not working anyway. Besides, it can improve your battery life and get better power management. RehabMan wrote a [good guide](https://www.tonymacx86.com/threads/guide-disabling-discrete-graphics-in-dual-gpu-laptops.163772/) on how disabling the discrete graphics works, but unfortunately it does not apply to this laptop. Instead, follow [this guide](https://www.insanelymac.com/forum/topic/295584-disabling-nvidia-optimus-card-on-all-laptops/) to disable it.

## SSDTs

* `SSDT-PNLF.aml` for brightness patch thanks to [Rehabman's guide](https://www.tonymacx86.com/threads/guide-patching-dsdt-ssdt-for-laptop-backlight-control.152659/)
* `SSDT-USB.aml` for USB port patch thanks to [Rehabman's guide](https://www.tonymacx86.com/threads/guide-creating-a-custom-ssdt-for-usbinjectall-kext.211311/). `AppleBacklightFixup.kext` is required in combination with the `SSDT-PNLF.aml` above to get the brightness control working. Get it from [here](https://bitbucket.org/RehabMan/applebacklightfixup/downloads/).
* ~~`SSDT-CX20752.aml`~~ has been removed since I could not get the internal microphone to work with this patch. Instead, I got it working by manually modifying the `Info.plist` file in `CodecCommander.kext` to include the custom commands.

---

The DSDT and SSDTs are included in `CLOVER/ACPI/patched`.