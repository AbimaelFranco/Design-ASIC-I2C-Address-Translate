# Design-ASIC-I2C-Address-Translate
This project implements a custom ASIC that acts as an I²C address translator. It sits between a microcontroller (master) and an I²C device (slave) with a fixed address, letting the user configure a new one. This enables multiple identical devices to coexist on the same bus, even without software-configurable addresses.
