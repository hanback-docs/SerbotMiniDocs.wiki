Classes that can obtain IMU Sensor information of AIoT SerBot Mini

------------------
## Class Imu


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Imu(dev='can0',bitrate=500000)` : Imu object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`calibration()` : return imu sensor calibration result as (mag, accel, gyro, sys). range 0 ~ 3. 0 means no calibration. 3 means finish calibration.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`accel()` : return imu sensor accel value as (x, y, z)   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`magnetic()` : return imu sensor magnetic value as (x, y, z)   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`gyro()` : return imu sensor gyro value as (x, y, z)   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`euler()` : return imu sensor euler value as (x, y, z)   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`gravity()` : return imu sensor gravity value as (x, y, z)   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`quat()` : return imu sensor quat value as (w, x, y, z)   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`callback(func,repeat=1,param=None)` : set callback  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` : Function to use when calling Callback.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`repeat` : Can broadcast interval. repeat * 10ms <br/> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`param` : Parameters passed to the Callback function , Default None.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop callback and can broadcast.  
<br/>

* **Example**
~~~python
from pop.Imu import Imu
imu = Imu()
print("{}, {}, {}".format(imu.accel(),imu.gyro(),imu.magnetic()))

~~~

