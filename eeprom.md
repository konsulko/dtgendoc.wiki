# EEPROMs (I2C)
## Compatible Strings
* **\<manufacturer\>,24c00**
* **\<manufacturer\>,24c01**
* **\<manufacturer\>,24c02**
* **\<manufacturer\>,24c04**
* **\<manufacturer\>,24c08**
* **\<manufacturer\>,24c16**
* **\<manufacturer\>,24c32**
* **\<manufacturer\>,24c64**
* **\<manufacturer\>,24c128**
* **\<manufacturer\>,24c256**
* **\<manufacturer\>,24c512**
* **\<manufacturer\>,24c1024**
* **\<manufacturer\>,spd**

## Required Properties
* **reg** - the I2c address of the EEPROM


## Optional Properties
* **pagesize** - the length of the pagesize for writing. Please consult the manual of your device, that value varies a lot. A wrong value may result in data loss! If not specified, a safety value of '1' is used which will be very slow.


* **read-only** - this parameterless property disables writes to the eeprom



## Example

```
eeprom@52 {
        compatible = "atmel,24c32";
        reg = <0x52>;
        pagesize = <32>;
 };

```

