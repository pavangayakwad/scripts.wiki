# Boot from USB
Step 1: Update Raspberry Pi 5 Firmware (Only Once Needed)

Boot pi from SD card, connect to it on SSH, and run following commands

sudo apt update 
sudo apt full-upgrade (optional)
sudo rpi-eeprom-update

Follow the instructions to update firmware. You should now be on latest EEPROM with USB boot enabled.

🧰 Step 2: Flash Raspberry Pi OS to SSD

Enable SSH

Set hostname (e.g., raspi5)

Set username/password

Configure Wi-Fi if needed

Click Write.

✅ This will flash the OS and make the SSD bootable!

🔌 Step 3: Boot the Pi from the USB SSD
Plug the SSD into one of the blue USB 3.0 ports on the Pi 5.

**Remove the microSD card (if inserted).**

Power on the Pi.

Wait 30–60 seconds (first boot expands filesystem, sets up).