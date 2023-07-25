Class that moves by driving the motor of SerBot Mini

------------------
## Class DrivingBase
> Inherited Pop.DrivingBase DrivingBase class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DrivingBase(dev='can0',bitrate=500000)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`forward(speed=None)` : Method to move SerBot G forward  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : moving speed, 0 ~ 100  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`backward(speed=None)` : Method to move SerBot G backward  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : moving speed, 0 ~ 100  
<br/>

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`steering` : Steering left or right in forward or reverse situations, -1.0 ~ 1.0   
<br/>

* **Example**
~~~python
from pop.driving import Driving
import time 

drv = Driving()
drv.forward(10)
time.sleep(2)
drv.backward(40)
time.sleep(2)
drv.stop()

~~~