The weight of the Leg Part is (m) = density * volume

Volume= l * b * h = 32.5mm * 5mm * 118.2mm =  19.2075cm^3

Density of the acrylic sheet is 1.185 g/cm^3

Mass = 1.185 * 19.2075 = 22.765 g

Force = mass * acceleration due to gravity
Force = 0.02276 * 9.8 = 0.2232 N

Torque = Force * Radius = 0.2232 * 0.1182 = 0.0264 Nm = 0.2692 kg-cm

Total Torque = Torque * Factor of safety = 0.2692 * 1.5 = 0.4038 kg-cm

For a Torque of 0.4038 kg-cm, we require a **Tower pro SG-90 servo**.
We need 12 Tower pro SG-90 servo motors.


# POWER CALCULAIONS:
|SL NO|COMPONENTS|CAPACITY|QUANTITY|TOTAL CAPACITY|
|-----|----------|--------|--------|--------------|
|1|Servo Motor|6V,250mA|12|3000mA |
|2|UltraSonic sensor|5v,2mA|1|2mA|
|3|Arduino|5v,100mA|1|100mA|
|4|IR sensor|5V,5mA|1|5mA|


# Total Rating
|Voltage Rating| Current Rating| Current rating with FOS|
|--------------|---------------|------------------------|
|5v|107mA|107mA|
|6v|250mA|3000mA|

Total current required by device = 3107 mA

Required mAh = Total current * No of hours

Hours = 2

Required mAh = 6214 mAh

Hence we need 6214 mAh ,12 V battery . We can use MI company's 6500 mAh battery.

