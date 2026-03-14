# RecZone-Password-Dump
The process of recovering credentials from a Reczone Password Safe inspired by PenTest Partners research. I used a green CH341A programmer and micro grippers to interface with a GD25Q40 SPI Flash IC. By grounding the RST pad on the PCB to silence the MCU, I bypassed data contention and successfully dumped the plaintext hex using AsProgrammer.
