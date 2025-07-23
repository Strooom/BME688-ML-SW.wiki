# Files
You need 3 files:
* bme68x.h
* bme68x.c
* bme68x_defs.h

# Usage
## Instance
bme68x_dev is a struct to configure a physical BME68X sensor. As we have 2 physical sensors on the PCB, I created 2 instances
* sensor0
* sensor1

This object needs to be configured:
* set intf to BME68X_I2C_INTF to make it use I2C
* `read`, `write` and `delay_us` are function pointers, set them to your own implementation - check XXX for correct function signature
* set `intf_ptr` to the address of a uint8 holding the I2C address of the device.

## API
### SelfTest
`int8_t selfTestResult = bme68x_selftest_check(&sensor0);`
### Initialize
`int8_t initResult = bme68x_init(&sensor0);`

### Configure
```
struct bme68x_conf config0;
int8_t configResult = bme68x_set_conf(&config0, &sensor0);
```
