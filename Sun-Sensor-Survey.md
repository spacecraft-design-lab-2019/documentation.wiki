## Chosen Sun Sensor
[TSL2561](https://cdn-shop.adafruit.com/datasheets/TSL2561.pdf)

## Preliminary Survey
| Link | Mass | Dimensions | Voltage | Accuracy | Power | Interface | Price|
|------|------|------------|---------|----------|-------|-----------|------|
|https://www.adcolemai.com/wp-content/uploads/2019/02/AMA-MAI-Sun-Sensor.pdf|5.5g|80.80x19.05x2.03mm|3.3 or 5V|Unlisted|Unlisted|Analog Voltage range 3.3 or 5V|Unlisted
https://www.cubesatshop.com/product/nano-ssoc-a60-analog-sun-sensor/|4g|27.4x14x5.9mm|3.3 or 5V|<.5 deg|<2mA|4 analog voltage outputs|$2450|
https://www.cubesatshop.com/product/nss-cubesat-sun-sensor/|5g|33x11x6mm|5V|<.5 deg|<10mA|5 analog voltage outputs|$3300|
https://gomspace.com/shop/subsystems/attitude-orbit-control-systems/nanosense-fss-(1).aspx|2.2g|22x11x5mm|3.3V|<.5 deg|4mA|I2C|Unlisted|
http://bradford-space.com/products-aocs-cosine-sun-sensors.php|24g|30x30x14.5mm|Unlisted|3 deg|Unlisted|Analog voltage|Unlisted|
https://www.cubesatshop.com/wp-content/uploads/2016/06/Sun-Sensor-Spec-20151002.pdf|Unlisted|5.08x1.905x0.20cm|Unlisted|Unlisted|Unlisted|250mV output|$5940 for 6|

## New list with I2C requirement
| Name | Mass | Works at 3.3 V? | Dynamic Range | I2C Addresses | Dimensions | Link | 
|------|------|-----------------|---------------|---------------|----------- | ---- |
|APDS-9306-065|Unlisted|Y|18,000,000:1|I can't find|2x2x.65mm|https://www.digikey.com/product-detail/en/APDS-9306-065/516-3578-1-ND/6685435/?itemSeq=307826687


## Takeaways and Questions
- How many do we really need here? 1 for each face? Is 1 2 axis sensor adequate?
- If we only need coarse sensing, can we just use the solar panel voltages? See [this](https://ufdc.ufl.edu/AA00062245/00001) paper. 
- Seems that ~.5 deg accuracy is reasonable, and if we can do a single 2 axis sensor, the top choices seem to be 1) SSOC-A60, 2) NSS Cubesat sun sensor 