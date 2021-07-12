# Motor sizing-
|SL NO|OBJECT|MASS(IN KG)|AREA(IN mm^2)|VOLUME(IN mm^3)|
|-----|------|-----------|-------------|---------------|
|1|Robotic arm-4|0.08496KG|3000mm^2|72000mm^3|
|2|Extra bar-2|0.0138562KG|978.55mm^2|11742.6mm^3|
|3|Wheels-4|0.20465KG|4634.45mm^2|222453.6mm^3|
|4|Container-1|0.486KG|171212.978mm^2|683206.792mm^3|
|5|Body of bot|0.559KG|(29685.8+26000)=55685.8mm^2|(698972+22800)=721772mm^3|

Total mass of the bot is =1.34235kg

Torque =(Mass)(perpendicular distance)=1.34235*0.3=1.19kg/cm

For above Torque the rated rpm at 12 would be 100rpm
Therefore ,each motor of 50 rpm is required.
# Battery sizing-
|Quantity required|Components|Voltage|Current|Current *FOS(1.2)|
|-----------------|----------|-------|-------|-----------------|
|2|DC Geared motor|12V|300mA*2=600mA|720mA|
|1|ARDUINO,SENSOR|5V|100mA*1=100mA|120mA|

|VOLTAGE|CURRENT|
|-------|-------|
|12V|720mA|
|5V|120mA|

ADAPTER SPECIFIACTION-
1-12V,1A
2-5V,1A

BATTERY CAPACITY
|VOLTAGE|AMPHERE-HOUR|
|-------|------------|
|12V|5.76Ahr|
|5V|0.96Ahr|
 
