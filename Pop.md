-----------
## Class Camera
> Camera

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Camera(width=224, height=224, auto_load=True)` : Camera object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : camera width. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : camera height. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`auto_load` : set auto load

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load()` :   
&nbsp;&nbsp;&nbsp;&nbsp;`show()` : display camera image  
&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop display camera image  
<br/>

* **Example**
~~~python
from pop import Camera
import time 

cam = Camera()
cam.show()
time.sleep(5)
cam.stop()
~~~