# Network-Based Software Update (OTA-Style)

QT supports remote software updates over a network connection using the Raspberry Pi Zero W.  
While this is not traditional microcontroller-level OTA firmware flashing, it provides a practical OTA-style update mechanism suitable for Linux-based embedded systems.

---

## What “OTA” Means in This Project

In the context of QT:

- Software updates are delivered **over a network connection**  
- Updates do **not** involve flashing bare-metal firmware  
- The Raspberry Pi runs a Linux OS, enabling file-based updates

This approach is commonly referred to as **OTA-style or network-based updates** rather than true microcontroller OTA.

---

## Update Approach

The update mechanism is designed around simplicity and reliability.

- A new application version is packaged as an archive or update bundle  
- The device checks for updates or receives them manually over the network  
- Updated files replace the existing application code  
- The application restarts to apply changes

No physical access to the device is required once network connectivity is established.

---

## Typical Update Flow

1. QT connects to a local network using Wi-Fi  
2. A new software version is uploaded via HTTP, SCP, or a local server  
3. Application files are replaced on the Raspberry Pi filesystem  
4. Services or scripts restart the application safely  

---

## Safety Considerations

- Application updates are isolated from the operating system  
- Rollback is possible by keeping a backup of the previous version  
- Updates are applied only after successful file transfer  
- System services can be used to ensure auto-restart after failure  

---

## Limitations

- This method does not update the Linux kernel or bootloader  
- Power loss during update can corrupt application files if not handled carefully  
- Requires network availability  

---

## Why This Approach Was Chosen

- Raspberry Pi Zero W runs a full Linux OS  
- File-based updates are simpler and more flexible  
- No need for complex bootloaders or flashing tools  
- Suitable for iterative development and experimentation  

---

## Summary

QT uses a network-based update mechanism that achieves OTA-style functionality on a Raspberry Pi Zero W.  
Although it differs from traditional microcontroller OTA, it provides a reliable and practical way to update software remotely without physical access.
