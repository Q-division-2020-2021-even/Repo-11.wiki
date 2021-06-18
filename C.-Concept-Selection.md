 ## PUGH CHART
|DESIGN OBJECTIVES| WEIGHTS | DESIGN 1 | DESIGN 2 | DESIGN 3 | DESIGN 4 |
|-----------------|---------|----------|----------|----------|----------|
| Safety | 9|-| ++ | Datum | + | 
| Ease to use | 7 |-| +| Datum | + |
|Rope walking| 8|-| +| Datum | -|
|Carry load | 6|+| ++| Datum | +|
|Space | 6 |-| -| Datum| -|
|Cost | 5 |+| -| Datum | -| 
|Score(+)||11| 45| 0 | 22|
|Score(-)| |-30|-11|0|-19|
|Total||-19|34|0|3|

## JUSTIFICATION 
|DESIGN NO. | OBJECTIVES | SCORE ALLOCATION | JUSTIFICATION FOR THE SCORES |
|-----------|------------|------------------|------------------------------|
|1|Safety| -9 |As more sensors are used the radiation can harm us.|
||Ease to use| -7 |Use of flat surfaces and wheels make the robot heavier.|
||Rope walking|-8|Walking on the rope using wheels is difficult|
||Carry load|+6|Use of flat surface gives more surface area|
||Space|-6|Use of sensor, wheels, and flat surface occupies more space.|
||Cost|+5|Expensive components are used.|
|2.|Safety|+18|The components used are harmless |
||Ease to use|+7|The components used are lighter.|
||Rope walking|+8|Pulleys and use of four-legged arm .|
||Carry load|+12|Containers used have more surface area.|
||Space|-6|Use of four-legged arms and container requires more space .|
||Cost|-5|No other expensive parts are used .|
|3.|Safety|0|-|
||Ease to use|0|-|
||Rope walking|0|-|
||Carry load|0|-|
||Space|0|-|
||Cost|0|-|
|4.|Safety|+9|No harmful components are used  |
||Ease to use|+7|Light weight components are used.|
||Rope walking|-8|Use of two-legged arms and wheels.|
||Carry load|+6|Compared to use of the net, cloth bag is efficient.|
||Space|-6|Use of legs and wheels and speakers require more space.|
||Cost|-5|No other expensive components are used.|
## SELECTED DESIGN.
### DESIGN 2.
![](https://github.com/Q-division-2020-2021-even/Repo-11/blob/main/photo_2021-06-17_16-26-59.jpg)

->Ultra sonic sensors are used for sensing rope and it is also used to sense if any obstacle come in between shifting.

->Containers are used to carry the payload.

->Use of 4 legged arms with curved tips with 4 pulleys.

->AA battery connected to double shaft DC motors used with battery holder.

->LED light is used for any kind of indication. (for e.g.  Overload or malfunction in electronic components)

## PRODUCT ARCHITECTURE.

###  Function clustering

|Walking on the rope|Shifting of the objects|Indications|
|-------------------|-----------------------|-----------|
|Sense the rope.|Shift the objects from one place to another.|It have alert when overloaded.|					
|Grip on rope.|Stabiliy while carrying payload.|If any problem occurs then the bot stops at the location.|			
|Balance on the rope.|Carry the payload without any damage.|As the robot reaches the location  the LED should blink.|		
|Move smoothly on rope .|Store the objects.||		
|Move in horizontal direction.|||
|Move in backward direction.|||	
|Move in forward direction.|||

 ### Subsytem List
|SL. No.|Subsystem|
|-------|---------|
|1|Walking.|
|2|Shifting the objects.|
|3|Indications.|
	
### Interaction between subsystems.	
	
|Walking unit|Shifting unit|Indication unit|
|------------|-------------|---------------|
|Energy|YES|NO|
|Data|YES|NO|
|Material|NO|YES|

|Shifting unit|Walking unit|Indication unit|
|-------------|------------|---------------|
|Energy|YES|NO|
|Data|YES|NO|
|Material|YES|YES|

|Indication unit|Walking unit|Shifting unit|
|---------------|------------|-------------|
|Energy|NO|YES|
|Data|YES|NO|
|Material|NO|YES|


