The main flight computer shall comprise the components documented in: [Issue #13](https://github.com/spacecraft-design-lab-2019/documentation/issues/13)

# Mainboard Connectors

<table>
<tr><th>Primary Flat Flex Connector <br/> PN: XF2M-2415-1A </th><th>OpenMV Flat Flex Connector</th><th>Battery Connector</th><th>Micro USB Connector</th></tr>
<tr><td>

| Pin # | Signal Name |
|----|-----------------------------|
|  1 | 3V3                         |
| 2  | GND                         |
| 3  | BATT_P                      |
| 4  | BATT_N                      |
| 5  | BURN1                       |
| 6  | BURN2                       |
| 7  | SDA                         |
| 8  | SCL                         |
| 9  | COIL1_P                     |
| 10 | COIL1_N                     |
| 11 | COIL2_P                     |
| 12 | COIL2_N                     |
| 13 | COIL3_P                     |
| 14 | COIL3_N                     |
| 15 | COIL4_P                     |
| 16 | COIL4_N                     |
| 17 | COIL5_P                     |
| 18 | COIL5_N                     |
| 19 | COIL6_P                     |
| 20 | COIL6_N                     |
| 21 | KILL1_A                     |
| 22 | KILL1_B                     |
| 23 | KILL2_A                     |
| 24 | KILL2_B                     |

</td><td valign="top">

| Pin # | Signal Name |
|-------|-------------|
| 1     | MISO        |
| 2     | MOSI        |
| 3     | SCK         |
| 4     | CS_CAM      |
| 5     | GND         |
| 6     |  BATT_P     |
| 7     | BATT_N      |
| 8     | EN_CAM      |
| 9     |             |
| 10    |             |

</td><td valign="top">

| Pin # | Signal Name |
|-------|-------------|
| 1     | BATT_P      |
| 2     | BATT_N      |
| 3❓   | TEMPERATURE❓|


</td><td valign="top">

| Pin # | Signal Name |
|-------|-------------|
| 1     | VUSB        |
| 2     | D+          |
| 3     | D-          |
| 4     | GND         |

</td></tr> </table>

# Mainboard Components

IMU:
* [BMX 160](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BMX160-DS000.pdf)

Regulator (Used for USB power ONLY):
* [TPS82740](http://www.ti.com/lit/ds/symlink/tps82740a.pdf)

Radios:
* [SX1280](https://semtech.my.salesforce.com/sfc/p/#E0000000JelG/a/2R000000HTI4/iC61OCzFMHKJg6nnANoLXiE4TSEwP4woESSy65A.mVg)
* [RFM98W](https://cdn.sparkfun.com/assets/learn_tutorials/8/0/4/RFM95_96_97_98W.pdf)

Connector:
* [XF2M-2415-1A](https://www.mouser.com/datasheet/2/307/en-xf2m-1128327.pdf)

Microcontroller:
* [ATSAMD21G18A-MU](https://www.mouser.com/datasheet/2/268/60001507E-1660031.pdf)