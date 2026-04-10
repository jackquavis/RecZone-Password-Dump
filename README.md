# Recovering RecZone Password Safe Passwords
#### TLDR

The process of recovering credentials from a Reczone Password Safe is inspired by PenTest Partners' research. I used a green CH341A programmer and micro grippers to interface with a GD25Q40 SPI Flash IC. By grounding the RST pad on the PCB to silence the MCU, I bypassed data contention and successfully dumped the plaintext hex using AsProgrammer.

#### Reczone-Data-Recovery

This project documents the recovery of plaintext credentials from a Reczone Password Safe using low-cost hardware tools. Inspired by research from PenTest Partners, this repository details how to bypass MCU interference to extract data from a GigaDevice GD25Q40 SPI Flash chip.

#### Background

A security audit by PenTest Partners [("Hacking hardware password managers: The Reczone")](https://www.pentestpartners.com/security-blog/hacking-hardware-password-managers-the-reczone/) confirmed that this device stores user credentials in plaintext on its internal memory. While their research utilized a Raspberry Pi, this project adapts the methodology for the CH341A USB Programmer.

#### Hardware Requirements

* **Programmer:** CH341A USB Programmer (Green PCB version)
* **Interface:** Micro grippers (more stable connection than standard SOIC8 clips)
* **Target Device:** Reczone Password Safe
* **Memory Chip:** GigaDevice GD25Q40 (4Mbit SPI Flash)
* **Jumper Wire:** For grounding the Reset (RST) pad; in my case, a paperclip

#### Software Requirements

* **Operating System:** Windows / Linux / Mac
* **Programming Tool:** AsProgrammer (Windows) / FlashROM or IMSProg (Linux/Mac)

#### Connection Diagram

This table shows how to map the connections from the **GD25Q40** pins to the **CH341A** via your adapter board. It's easy enough to line them up using the pinout labels provided on the programmer.

| **GD25Q40 Pin** | **Function** | **CH341A Socket Pin** |
| --------------- | -------------------- | --------------------- |
| **1** | CS (Chip Select)     | CS                    |
| **2** | DO (Data Out / MISO) | MI                    |
| **4** | GND (Ground)         | GND                   |
| **5** | DI (Data In / MOSI)  | MO                    |
| **6** | CLK (Clock)          | CLK                   |
| **8** | VCC (3.3V Power)     | 3.3V                  |

To get a clean read, you must prevent the onboard processor from communicating with the memory chip simultaneously:

1. Locate the RST test point on the left edge of the PCB.
2. Connect a jumper wire from the RST pad to a GND pad.
3. This holds the MCU in a "Reset" state, freeing the SPI bus for the CH341A.
4. Open AsProgrammer, select the GD25Q40 (or click the Read ID button), and click Read IC.

#### Findings

The resulting hex dump contains the stored passwords in plaintext, confirming the lack of encryption on the physical storage layer.

---

#### Photos
![IMG2](https://github.com/user-attachments/assets/026a154e-4fb1-464f-a6b2-cb3d45dcd473)
![IMG4](https://github.com/user-attachments/assets/7adacccc-7cff-4345-ac4b-f06f67a07224)


#### References

* PenTest Partners. "Hacking hardware password managers: The Reczone." Available at: [https://www.pentestpartners.com/security-blog/hacking-hardware-password-managers-the-reczone/](https://www.pentestpartners.com/security-blog/hacking-hardware-password-managers-the-reczone/)
