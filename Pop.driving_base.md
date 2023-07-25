Pop.driving_base  

------------------
## Class DrivingBase


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DrivingBase(dev='can0',bitrate=500000)` : Class for moving OmniWheel driving body based on CAN communication.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`move(angle, speed=None)` : CAN communication based motion command.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`angle` : angle of motion of an object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : speed of motion of an object  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`rotate(speed=None)` : Method to rotate in place   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : moving speed, 0 ~ 100   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop object movement    
<br/>

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

* **Example**
~~~python
from pop.driving_base import DrivingBase

~~~