

# Status of Samsung Galaxy A52s 5G

The development for the Windows Port is currently scheduled as follows:

- ~~Milestone #0: Early UEFI/OS bring up, proof of concept~~ Completed!
- Milestone #1: SoC hardware bringup in Windows OS, end goal is to have all hardware blocks/components of the SoC in a functional or communicating state by the end of the milestone, but not have it interface with the OS if it isn't already done. **In progress!**
- Milestone #2: Bug fixes, this is where we will fix major issues like crashes, etc
- Milestone #3: Calibration/Tuning, calibrate everything to work as it should be.
- Milestone #4: To be defined?

_No ETA will be provided for **any** of these development phases_

---

Global progress: 66.00%

| Feature                | Description                                                                                                    | Working state |
|------------------------|----------------------------------------------------------------------------------------------------------------|---------------|
| ⌨️ Side buttons        |                                                                                                                | ✅             |
| ♋ Cellular Calls       |                                                                                                                | ❌             |
| ♋ Cellular Data        | Read [Detailed Status](#detailed-status)                                                                       | ❌             |
| ♋ Cellular Texts       |                                                                                                                | ❌             |
| ♋ WiFi                 |                                                                                                                | ✅             |
| 🌡️ Thermal sensors      |                                                                                                                | ✅             |
| 🎆 GPU                  | Read [Detailed Status](#detailed-status)                                                                       | ❌             |
| 👆 Touchscreen          |                                                                                                                | ✅             |
| 💤 Modern Standby       |                                                                                                                | ✅             |
| 📌 GPS                  |                                                                                                                | ✅             |
| 📦 UFS                  |                                                                                                               | ✅             |
| 💾 SD Card              |                                                                                                                | ✅             |
| 📲 Display              |                                                                                                                | ✅             |
| 📳 Vibration motor      |                                                                                                                | ✅             |
| 📸 [Camera Flash](https://gist.github.com/gus33000/8720db998a7ab9c164bd6a96e00dac32) |                                                   | ❌             |
| 🔋 Battery              |                                                                                                                | ✅             |
| 🔌 Charger              |                                                                                                                | ✅             |
| 🔵 Bluetooth            |                                                                                                                | ✅             |
| 🧭 Sensors              |                                                                                                                | ✅             |
| 🧮 SoC Cores            |                                                                                                                | ✅             |
| 🪵 USB C               | Requires power delivery. PD Driver is WIP                                                                      | ⚠️             |
| 📸 Camera Sensor        | ICP is not functional                                                                                          | ❌             |
| 🔊 Audio               |                                                                                                                | ❌             |
| 🧬 Fingerprint scanner  |                                                                                                                | ❌             |
| 🛡️ TPM (Software backed) |                                                                                                                | ✅             |

# Detailed Status

## 🎆 GPU

Windows GPU driver has a bug with DSC (Display Stream Compression) mode display panels, making display unusable.
Attemts to disable DSC mode on Galaxy A52s display panel were so far unsuccessful.

## ♋ Cellular

Samsung devices with Qualcomm SoCs have a customized modem implementation, it is currently unknown what exactly causes the modem not to work
