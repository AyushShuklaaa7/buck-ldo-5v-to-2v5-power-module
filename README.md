# buck-ldo-5v-to-2v5-power-module
A custom PCB for dual-stage power regulator that combines the high efficiency of the TPS62160 Buck converter with TPS7A02 LDO. Designed for 5V input to 2.5V output applications.

📌 Overview
This project implements a two-stage power regulation approach to achieve both efficiency and clean output, making it suitable for sensitive electronic applications.

📸 Preview

![3D View](Screenshot 2026-08-02 143147.png)
![PCB](Screenshot 2026-08-02 143109.png )
![Schematic](Schematics.png)

⚙️ Key Components
Buck Converter: TPS62160
LDO Regulator: TPS7A02
Input: USB Type-C (5V)
Output: 3-pin header
Indicator: Power LED

🧠 Design Approach

The design follows a two-stage regulation architecture:
Buck Converter (TPS62160): A high-efficiency switching regulator used to step down the input voltage from 5V while keeping power loss and heat generation low.
LDO Regulator (TPS7A02): A low-dropout linear regulator used after the buck stage to smooth out voltage ripple and provide a clean and stable 2.5V output.

Together, this setup balances efficiency with low-noise performance.

✨ Features
Efficient voltage step-down using buck converter
Low-noise output using LDO stage
USB-C based power input
Compact PCB design
Suitable for sensitive/analog circuits

🛠 Tools Used
KiCad (Schematic & PCB Design)



Author

Ayush Shukla

