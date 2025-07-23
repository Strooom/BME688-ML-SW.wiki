# Files
You need 3 files:
* bme68x.h
* bme68x.c
* bme68x_defs.h

# Usage
bme68x_dev is a struct to configure a physical BME68X sensor. As we have 2 physical sensors on the PCB, I created 2 instances
* sensor0
* sensor1

This object needs to be configured:
* set intf to BME68X_I2C_INTF to make it use I2C
* `read`, `write` and `delay_us` are function pointers, set them to your own implementation - check XXX for correct function signature
* set `intf_ptr` to the address of a uint8 holding the I2C address of the device.