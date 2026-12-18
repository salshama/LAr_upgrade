# LAr_upgrade

Bench scripts for the I2C devices on a liquid-argon calorimeter upgrade board, from work with the ATLAS LAr group at the University of Victoria.

A Bus Pirate on `/dev/ttyUSB0`, at 115200 baud, talks to the board. The scripts need that device on the serial port.

## Scripts

- `set_i2c.py` resets the Bus Pirate, selects I2C at 100 kHz, turns its power supply on, lists the devices on the bus, and writes then reads one register as a connectivity check.
- `I2C_Adapter.py` is a small class for the same link. `write_register` and `read_register` take a device address and a register. A write is read back, and the call raises an exception if the value does not match. The class is written for a general I2C device and for an lpGBT.
- `My_I2C_Adapter.py` uses that class to read the temperature sensor, write the clock-chip registers from a dump file, and read the power-regulator voltage and current.
- `temp_sensor.py` reads the local sensor temperature (register `0x00`) and the remote board temperature (register `0x01`). Each reading is appended, with a timestamp, to a text file.
- `clock.py` programs the clock chip from a register dump and reads the registers back. `s10DevkitClocks.txt` is the Stratix 10 development-kit clock configuration. `s10DevkitClocks_modified.txt` is the version the script writes.
- `power.py` reads input voltage, output voltage, input current, and output current. Output voltage and output current are read page by page, from `0x0` to `0xF`. The PMBus linear values are converted to volts and amps, and the script prints the input and output power. Readings are appended to `input_voltage.txt`, `output_voltage.txt`, `input_current.txt`, and `output_current.txt`.

`query_local_temp.txt` and `query_remote_temp.txt` are temperature logs from the bench, about 17 MB each. They are recorded output, not configuration.

## Running

Connect the Bus Pirate and check that it appears as `/dev/ttyUSB0`. Run one script at a time. `power.py`, `clock.py`, `temp_sensor.py`, and `set_i2c.py` each open the serial port themselves, and `My_I2C_Adapter.py` opens the same port through `I2C_Adapter`. The Python dependency is `pyserial`.
