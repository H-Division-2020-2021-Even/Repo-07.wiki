The weight of the Leg Part is (m) = density * volume

Volume= l * b * h = 32.5mm * 5mm * 118.2mm =  19.2075cm^3

Density of the acrylic sheet is 1.185 g/cm^3

Mass = 1.185 * 19.2075 = 22.765 g

Force = mass * acceleration due to gravity
Force = 0.02276 * 9.8 = 0.2232 N

Torque = Force * Radius = 0.2232 * 0.05 = 0.1135 Nm = 1.157 kg-cm

Total Torque = Torque * Factor of safety = 1.157 * 1.5 = 1.73 kg-cm

## The motor with rated rpm of 60 is required.

# POWER CALCULAIONS:
|SL NO|COMPONENTS|CAPACITY|QUANTITY|TOTAL CAPACITY|
|-----|----------|--------|--------|--------------|
|1|DC geared motor|12V,300mA|2|600mA|
|2|PIR sensor|5v,10mA|2|20mA|
|3|Arduino|5v,100mA|1|100mA|
|4|LCD display|5v,200mA|1|200mA|
|5|Buttons|5v,5mA|4|20mA|
|6|Buzzer|5v,50mA|1|50mA|
|7|LED light|5v,20mA|3|60mA|

# Total Rating
|Voltage Rating| Current Rating| Current rating with FOS|
|--------------|---------------|------------------------|
|5v|450mA|540mA|
|12v|600mA|720mA|

# Battery Requirements
## For 4 hours of back up:
1. 12v,720ma-2.8Ah of battery
2. 5v,540ma-1.9Ah of battery

# Adapter Required:
1) 12v,1A
2) 5v,0.5A 