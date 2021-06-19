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


