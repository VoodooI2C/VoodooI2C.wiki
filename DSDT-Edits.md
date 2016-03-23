### I2C controllers not appearing in IOReg

In order to run VoodooI2C, it may be the case that you have to edit your DSDT. This is normally solved by applying the OS Check Fix (Windows 8) that can be found in RehabMan's laptop patch repo. To confirm that this DSDT patch has worked, open up IORegExplorer and search for `I2C0` or `I2C1`. You should find them in the list on the left. If not, visit the [Gitter Chat](http://www.gitter.im/alexandred/VoodooI2C) and provide @alexandred with a copy of you IOReg from IORegExplorer v2.1 - this can be found here: http://www.tonymacx86.com/audio/58368-guide-how-make-copy-ioreg.html .

### Disable I2C Devices

Sometimes, VoodooI2C does not like it when two devices are on the same I2C controller (such as a touchscreen an accelerometer). If your BIOS does not support switching these devices off individually, you can manually switch them off from the DSDT. First identify the ID of the device you want to switch off. You can do this from IORegExplorer by switching the view to IOACPIPlane in the top left. This will give you a parent-child view of the system's devices. Scroll down until you find the offending I2C controller. You will see its children. Choose the device you want to disable, on the right you will see a model name, for example `SYNA7500`, next to the label 'name'. Search this name in your DSDT until you get something that looks like this:

```
            Device (TPL0)
            {
                Name (_ADR, Zero)  // _ADR: Address
                Name (_HID, "SYNA7500")  // _HID: Hardware ID
                Name (_CID, "PNP0C50")  // _CID: Compatible ID
                Name (_UID, One)  // _UID: Unique ID
                Name (_S0W, 0x04)  // _S0W: S0 Device Wake State
                Method (_DEP, 0, NotSerialized)  // _DEP: Dependencies

                ....
                ....
                ....
             
                Method (_STA, 0, NotSerialized)  // _STA: Status
                {
                    If (LEqual (And (SDS1, One), One))
                    {
                        If (LEqual (RST1, Zero))
                        {
                            Return (0x0F)
                        }
                        Else
                        {
                            If (LEqual (RST2, Zero))
                            {
                                Store (One, RST2)
                                Store (Timer, TMRV)
                            }
                            Else
                            {
                                Divide (Subtract (Timer, TMRV), 0x2710, , Local0)
                                If (LGreater (Local0, TMRI))
                                {
                                    Store (Zero, RST2)
                                    Store (Zero, RST1)
                                }
                            }

                            Notify (TPL0, One)
                            Return (Zero)
                        }
                    }
                    Else
                    {
                        Return (Zero)
                    }
                }

                ....
                ....
                ....
            }
```
You will want to modify the `_STA` method so it looks like this (don't delete anything, just add the line):

```
Method (_STA, 0, NotSerialized)  // _STA: Status
{
Return (Zero)

....
....
....
}
```
Recompile your DSDT and that should disable that specific device.