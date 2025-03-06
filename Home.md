# EON800 Firmware Update Procedures


## How to Update TGS Firmware
### Tools Required:
- TGS
- TGS Input Lead
- Ethernet Cable
- Linux/Windows PC with EON800 Flashing Utility
- EON800 TGS firmware binary (eon800-gpcu-pcb-X.X.bin)

### Instructions:
- Download the latest version of the EON800 TGS Firmware from the Releases section on
the EON800 release page (https://github.com/XM2Labs/EON800-TGS-Firmware-Releases)
- Plug the TGS input lead into the TGS
- Connect the PC to the TGS by plugging in the ethernet cable
- Hold down the 3 user buttons on the front of the TGS under the LCD screen
- While holding down the 3 user buttons, turn on the TGS
- The TGS should boot into bootloader mode which is indicated by the status LED above the
LCD screen rapidly flashing red, orange, and green
- Ensure that the connected PC is on the correct network by setting the IP address of the PC
to 192.168.2.10 and the subnet mask to 255.255.255.0
- Open the EON800 Flashing Utility application on the PC
- On the flashing utility, it should show the TGS is connected and should automatically
select the TGS in the device selection drop down as show below
- Click the “Select Firmware” box and navigate to where you downloaded the EON800 TGS
firmware file and select it
- The “Select Firmware” box should now show the name of the firmware version you
selected as shown below
- Click the “Flash” button to begin the flashing procedure
- Note: the flashing LED will slow down during the flashing procedure
- After about 30 seconds, the flashing procedures should be completed and you will be
prompted with a notification shown below
- Click “OK” exit the flashing utility
- Turn the TGS off, wait 5 seconds, then turn it back on again
- The TGS should boot up with the EON800 logo and show the new version number at the
bottom of the screen


## How to Update APU Firmware
### Tools Required:
- TGS
- TGS Input Lead
- Ethernet Cable
- Linux/Windows PC with EON800 Flashing Utility
- EON800 APU
- 2x EON800 Backup Batteries
- Fiber patch cable
- EON800 APU firmware binary (eon800-apu-firmware-X.X.bin)

### Instructions:
- Download the latest EON800 APU firmware (https://github.com/XM2Labs/EON800-APU-Firmware-Releases)
- Plug in TGS to 240V power
- Connect TGS fiber port to APU fiber port using the fiber patch cable
- Connect the PC to the TGS with the ethernet cable
- Note: Make sure your PC is still set to the same network settings as used before to update the TGS (IP Address of 192.168.2.10 and subnet mask of 255.255.255.0)
- While pressing in the 3 buttons on the TGS, power the TGS on
- Note: This will boot the TGS into bootloader mode which is required for APU flashing
- Open up the EON800 Flashing Utility on the PC
- Power on the APU with the 2 backup batteries
- The flashing utility should now show both the TGS and the APU are connected
- Note: The APU HV LED should be flashing twice per second to indicate that it is in bootloader mode. If the HV LED is doing a short flash once every 3 seconds than the APU has jumped to the main firmware and needs to be power cycled to get back into bootloader
mode
- Select the APU from the device drop down menu
- Select the APU firmware binary by clicking the “Select Firmware” button
- Click the “Flash” button to begin flashing the new firmware binary
- After about 5 seconds the flashing should be complete and pop up with a message saying it has been flashed
- Close the EON800 Flashing Utility before powering off the APU and TGS
- Note: This is because if the APU receives any messages from the Flashing Utility while still in bootloader mode, it will stay in bootloader mode until it is power cycled
- You can now safely turn off the TGS and APU