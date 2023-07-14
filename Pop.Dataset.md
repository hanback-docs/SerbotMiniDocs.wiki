Pop.Dataset is an easy and fast training library for robot control.  


------------------
## Function Collector

The code to use the Collector method :   
```python
from pop.Dataset import Collector
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Collector(name=None)` : Display widget for collecting data.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name` : Type of data that be collected.  


-----------
# Pop.CAN

Pop.CAN is easy and fast educational Library for CAN Protocol. It supports can communication and provides motor control and sensor monitoring using CAN communication.  


------------------
## Class Can
> Class used whe using CAN interface.  

The code to import the Can Class :   
```python
from pop.CAN import Can
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Can()` : Can Object.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`write(msg_id, buf, is_extended=False)` : Sends a message via can communication.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`msg_id` : Number of Message ID.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`buf` : It is a message to be transmitted through can communication.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`is_extended` : Check if the set ID is extended id.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`read(timeOut=2)` : Recv a message via can communication.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`timeOut` : Time to wait for message.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setFilter(can_id, mask)` : Set the id filter for incoming messages.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`can_id` : Can message id.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mask ` : Can filter mask.  


------------------
## Class OmniWheel
> This class controls OmniWheel using Can communication.  

The code to import the OmniWheel Class :   
```python
from pop.CAN import OmniWheel 
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`OmniWheel()` : OmniWheel Object.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`wheel(id, value)` : Control wheel.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`id` : set control motor.  1 means enable. 0 means disable.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 bit : Front motor  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 bit : Left motor  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 bit : Right motor      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` :  motor speed data( 3 array , [0, 0, 0])  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;100 is stop, 101 ~ 200 is forward. 0 ~ 99 is backward. 200 means forward 100% speed. 0 means backward 100% speed.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Front motor speed  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Left motor speed    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Right motor speed  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setObstacleRange(ultra_distance=20)` : Obstacle detection distance setting.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ultra_distance` : Ultrasonic sensor detection distance. Range is 20~180. From 21, obstacle function work.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setPidControl(enable)` : Set PID Control. In motor speed 61~139, PID function do not work.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`enable` : True is enable. False is disable.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : all motor stop.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`encoderEnable(sensor_id=0x07,time=0x00)` : Enable encoder broadcast.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sensor_id` : set broadcast data.  1 means enable. 0 means disable.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 bit : Front motor data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 bit : Left motor data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 bit : Right motor data        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : set broadcast interval time.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`encoderDisable()` : Disable encoder broadcast.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`ultraEnable(sensor_id=0x07,time=0x00)` : Enable ultrasonic sensor broadcast.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sensor_id` : set broadcast data.  1 means enable. 0 means disable.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 bit : Rear ultrasonic data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 bit : Left ultrasonic data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 bit : Right ultrasonic data     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : set broadcast interval time.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`ultraDisable()` : Disable ultrasonic sensor broadcast.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`battEnable(time=0x00)` : Enable battery volt, NTC broadcast.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : set broadcast interval time.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`battDisable(disable=[0x00,0x00])` : Disable battery volt, NTC broadcast.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`disable` : [0] for volt, [1] for NTC. '0' means disable, '1' means enable.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`imuEnable(sensor_id=0x7F,time=0x00)` : Enable IMU sensor broadcast.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sensor_id` :  set broadcast data. 1 means enable. 0 means disable.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 bit : calibrate data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 bit : accel data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 bit : magnetic data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3 bit : gyro data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4 bit : euler data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5 bit : gravity data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 6 bit : quat data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : set broadcast interval time.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`imuDisable()` : Disable IMU sensor broadcast.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readStart()` : Start sensor read thread.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readStop()` : Stop sensor read thread.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readEncoder()` : Return encoder data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Front Encoder data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Left Encoder data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Right Encoder data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readUltra()` : Return ultrasonic sensor data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Rear ultrasonic sensor data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Left ultrasonic sensor data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Right ultrasonic sensor data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readAccel()` : Return IMU sensor accel data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Accel x data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Accel y data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Accel z data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readMagnetic()` : Return IMU sensor magnetic data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Magnetic x data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Magnetic y data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Magnetic z data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readGyro()` : Return IMU sensor gyro data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Gyro x data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Gyro y data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Gyro z data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readEuler()` : Return IMU sensor euler data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Euler x data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Euler y data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Euler z data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readGravity()` : Return IMU sensor gravity data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Gravity x data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Gravity y data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Gravity z data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readQuat()` : Return IMU sensor quat data. list type.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Quat w data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Quat x data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Quat y data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3] : Quat z data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`read_imu_calibration()` : Return IMU sensor calibration result data. list type.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Cali mag data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Cali accel data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2] : Cali sys data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`readBattery()` : Return battery volt, NTC data. list type.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[0] : Battery volt data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1] : Battery NTC data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setCallback(func, param=None)` : Set up callback function  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` : Battery volt data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`param` : Parameters passed to the Callback function , Default None.  