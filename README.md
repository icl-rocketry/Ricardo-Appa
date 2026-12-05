# Appa — Roll Control Board

ESP32-S3 board on the Ricardo bus driving 4 cold-gas solenoid valves for roll control.

**Blocks**
- Ricardo template: ESP32-S3, USB-C, CAN (SN65HVD230), logic power (LM66200 → MAX77827 → SC4215)
- Master switch: LM74810 ideal-diode + load switch on +16.8 V, SW-enabled (DEPLOY_EN), OV cutoff ≈21 V
- Current/voltage monitor: INA219 on a 2 mΩ shunt (I2C, 0x40) + BUS_VMON divider to ADC
- Valve drivers ×4: BSZ025N04LS low-side, 12 V Zener + Schottky flyback clamp,
  continuity sense via S-102T (1 mA) + LTV-247 opto → CONT0–3
- IMU: ICM-20608-G on SPI with data-ready interrupt