# Activity 1:Identify functions
|****Sl No****|****Functions from user perspective****|****Function from designer perspective****|
|-------------|---------------------------------------|------------------------------------------|
|1.|Lifting of the objects.|Carry the payload without any damage to the payload.|
|2.|Shift the objects from one place to other|Move in backward direction.|
|3.||Balance on rope.|
|4.||Move in horizontal direction.|
|5.||Move in forward direction.|
|6.||Move smoothly on the rope.|
|7.||Sense the rope.|
|8.||Grip on rope.|
|9.||Shift the objects from one place to other.|
|10.||Store the objects.|
|11.||It have to alert when overloaded.|
|12.||If any problem occurs then the bot stops at the location.|
|13.||As the robot reaches the location the LED should blink.|

# Activity 2
## Function tree
|Walking on the rope|Shifting the objects|Indications|
|-------------------|--------------------|-----------|
|Sense the rope.|Shift the objects from one place to other.|It have alert when overloaded.|
|Grip on rope.|Stability while carrying the payload.|If any problem occurs then the bot stops at the location.|
|Balance on the rope.|Carry the payload without any damage to the payload.|As the robot reaches the location  the LED should blink.|
|Move smoothly on rope.|Store the objects.|
|Move in horizontal direction.|
|Move in backward direction.|
|Move in forward direction.|

# Activity 3
## Morphological Chart
|Sl.no.|Subfunctions|Means 1|Means 2|Means 3|Means 4|
|------|------------|-------|-------|-------|-------|
|1|Sense the rope.|IR sensors.|Proximity sensors.|Ultra Sonic Sensor.|Photo electric sensors.|
|2|Grip on rope.|Self locking.|Apply hot glue.|Adhesive gum.|Curved tips.|
|3|Carry the payload.|Flat surface.|Container.|Cloth Bag.|Use of net.|
|4|Move horizontally.|Pulleys.|Streching arm.|Wheels.|Combitnation of legs and wheels.|
|5|Indication of Overloading.|Buzzer.|LED light.|Speakers.|LED screen display.|
|6|Stability.|4 Legged| 2 Legged|Gyroscope|Motar Encoder Sensor.|

# Activity 4-
## Which means have you used in the concepts?
|****Subfunctions****|****Concept 1****|****Concept 2****|****Concept 3****|****Concept 4****|Is Unique?Select Yes or No.|
|--------------------|-----------------|-----------------|-----------------|-----------------|---------------------------|
|Sense the rope.|IR sensors.|Ultra Sonic Sensors|Proximity sensors|Photo electric sensors|YES|
|Grip on rope.|Adhesive gum.|Curved tips|Self locking|Apply hot glue|YES|
|Carry the payload.|Flat surface|Container|Use of net|Cloth bag|YES|
|Move horizontally.|Wheels|Pulley|Streching arm|Combination of legs ang wheels|YES|
|Indication of overload.|Buzzer|LED Light|LED display screen|Speakers|YES|
|Stability.|Motor encoder sensor|4 Legged|Gyroscope|2 Legged|YES|



## Concept 1 Design_Chaitanya S S(1720):-
![](https://github.com/Q-division-2020-2021-even/Repo-11/blob/main/photo_2021-06-17_16-27-15.jpg)

->IR Sensors are used for sensing the rope.

->Flat surface is used to carry the payload.

->Wheels are used for walking on the rope.

->Buzzers are used for any kind of indication.


## Concept 2 Design_Sneha.Anchekar(1732):-
![](https://github.com/Q-division-2020-2021-even/Repo-11/blob/main/photo_2021-06-19_11-07-49.jpg)
->Ultra sonic sensors are used for sensing rope and it is also used to sense if any obstacle come in between shifting.

->Containers are used to carry the payload.

->Use of 4 legged arm with curved tips  with 4 pulleys.

->AA battery connected to double shaft DC motors used with battery holder.

->LED light is used for any kind of indication.

 
## Concept 3 Design_Kartik Patil(1716):-
![](https://github.com/Q-division-2020-2021-even/Repo-11/blob/main/photo_2021-06-17_18-51-55.jpg)

->Proximity sensors are used for sensing the rope.

->Net is used to carry the payload.

->Self Locking system is used for grip on rope and gyroscope used for stability.

->LED Screen display is used for any kind of indication.


## Concept 4 Design_Vijeta  Shetty(1747):-
![](https://github.com/Q-division-2020-2021-even/Repo-11/blob/main/photo_2021-06-17_16-28-46.jpg)                                                              

->Photoelectric sensors used for sensing the rope.                                                                                                                       

->Cloth bag is used for carrying the payload.

->2 Legged system used for walking on rope.

->Applying hot glue gives grip and speaker are used for indication.


## PRODUCT ARCHITECTURE.

###  Function clustering

|Walking on the rope|Shifting of the objects|Indications|
|-------------------|-----------------------|-----------|
|Sense the rope.|Shift the objects from one place to another.|It has alert when overloaded.|					
|Grip on the rope.|Stabiliy while carrying a payload.|If any problem occurs then the bot stops at the location.|			
|Balance on the rope.|Carry the payload without any damage.|As the robot reaches the location the LED should blink.|		
|Move smoothly on rope .|Store the objects.||		
|Move in the horizontal direction.|||
|Move in the backward direction.|||	
|Move in forwarding direction.|||

 ### Subsystem List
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










