Pop.Pilot is an easy and fast training library for robot control. This library can control the front wheels of two and four wheel drive vehicles with steering control.  

------------------
## Class Driver

The code to use the Driver method :   
```python
from pop.Pilot import Driver
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Driver(bus, addr, freq)` : Driver object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bus` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`addr` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`freq` :    
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`whl(id, value)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`id` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` :    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setSpeed(speed)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getSpeed()` :    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setDirection(degree)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`degree` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setSteer(degree)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`degree` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`move(degree=None, speed=None)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`degree` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`drive(steer=None, speed=None)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`steer` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`turnLeft()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`turnRight()` :   
<br/>

------------------
## Class joystick

The code to use the joystick method :   
```python
from pop.Pilot import joystick
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`joystick(callback=None)` : Joystick Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` :   
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : Display joystick.  
<br/>

------------------
## Class SerBot
> Class for easy control of AIoT SerBot Series.  

The code to use the SerBot method :   
```python
from pop.Pilot import SerBot
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`SerBot(bus=None)` : SerBot Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bus` :    

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`steering` : Steer the front wheel of the SerBot left or right. Specify a value between -1.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`correctError(value)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` :    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`turnLeft()` : Let the SerBot turn left in place.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`turnRight()` : Let the SerBot turn right in place.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setSpeed(speed)` : Control SerBot speed.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : Specify a value between 0 and 99.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getSpeed()` : Return current speed.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : Stop SerBot.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`forward(speed=None)` : Let the SerBot move forward.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : Specify a value between 0 and 99.
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`backward(speed=None)` : Let the SerBot move backward.   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : Specify a value between 0 and 99.
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`move(degree, speed)` : SerBot moves in the direction specified by degree.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`degree` : Specify the direction of movement.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` : Specify a value between 0 and 99.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`joystick()` : The SerBot is controlled using a virtual joystick.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setSensorStatus(ultrasonic=1,axis9=1,euler=0,gravity=0,quat=0,battery=0)` : Set broadcast sensor value. 1 means on. 0 means off. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ultrasonic` : Ultrasonic sensor value.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`axis9` : IMU sensor accel, magnetic, gyro value.    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`euler` : IMU sensor euler value.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`gravity` : IMU sensor gravity value.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`quat` : IMU sensor quat value.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`battery` : Battery volt, NTC value.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setUltrasonicEnable(sensor_id=0x07,time=0x00)` : Enable ultrasonic value broadcast.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sensor_id` : set broadcast data.  1 means enable. 0 means disable.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 bit : Rear ultrasonic data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 bit : Left ultrasonic data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 bit : Right ultrasonic data        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : set broadcast interval time. broadcast only 1 time when time set 0. If the time value is set to a value other than 0, broadcast continuously in units of 100ms.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setUltrasonicDisable()` : Disable ultrasonic value broadcast.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setIMUEnable(sensor_id=0x3F,time=0x00)` : Enable IMU value broadcast.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sensor_id` : set broadcast data. 1 means enable. 0 means disable.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 bit : calibrate data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 bit : accel data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 bit : magnetic data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3 bit : gyro data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4 bit : euler data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5 bit : gravity data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 6 bit : quat data     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : set broadcast interval time. broadcast only 1 time when time set 0. If the time value is set to a value other than 0, broadcast continuously in units of 100ms.      
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setIMUDisable()` : Disable IMU value broadcast.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setBattEnable(time=0x00)` : Enable battery volt, NTC value broadcast. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : set broadcast interval time. broadcast only 1 time when time set 0. If the time value is set to a value other than 0, broadcast continuously in units of 1 second.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setBattDisable()` : Disable battery volt, NTC value broadcast.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setObstacleDistance(ultra_distance=20)` : Set Obstacle Distance.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ultra_distance` : Range is 20 ~ 180. From 21, Obstacle function work.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getEncoder()` : Return Encoder value. [front, left, right]  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getUltrasonic()` : Return Ultrasonic value. [rear, left, right] 
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getAxis9()` : Return the [accel, magnetic, gyro]  value through the sensor mounted on the SerBot.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getAccel(axis=None)` : Return the accel value through the sensor mounted on the SerBot.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`axis` : Enter 'x' or 'y' or 'z' to return the gyro value of the axis. Return all if there is no input.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getMagnetic(axis=None)` : Return the magnetic value through the sensor mounted on the SerBot.   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`axis` : Enter 'x' or 'y' or 'z' to return the gyro value of the axis. Return all if there is no input.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getGyro(axis=None)` : Return the gyro value through the sensor mounted on the SerBot.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`axis` : Enter 'x' or 'y' or 'z' to return the gyro value of the axis. Return all if there is no input.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getEuler(axis=None)` : Return the euler value through the sensor mounted on the SerBot.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`axis` : Enter 'x' or 'y' or 'z' to return the gyro value of the axis. Return all if there is no input.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getGravity(axis=None)` : Return the gravity value through the sensor mounted on the SerBot.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`axis` : Enter 'x' or 'y' or 'z' to return the gyro value of the axis. Return all if there is no input.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getQuat(axis=None)` : Return the quaternion value through the sensor mounted on the SerBot.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`axis` : Enter 'w' or 'x' or 'y' or 'z' to return the gyro value of the axis. Return all if there is no input.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`getBattery()` : Return battery [volt, NTC] value.
<br/>


------------------
## Class Data_Collector
> Image data collection class for machine learning.  

The code to import the Data_Collector Class :   
```python
from pop.Pilot import Data_Collector  
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Data_Collector(separator, camera=None, auto_ready=True, save_per_sec=5)` : Data_Collector Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`separator` : Enter the purpose of data collection. 'Collision_Avoid' or 'Track_Follow'. In AIoT AutoCAR 3, 'Track_Follow_Turn' or 'Object_Follow' can be available.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`auto_ready` : Set whether to automatically configure a GUI screen to assist data collection.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`save_per_sec` : Amount of data stored per second.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : GUI display for data collection.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`ready()` : Construct a GUI screen to assist data collection. It is configured according to Collision Avoid or Track Follow.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_as_joystick(value)` : Save the image using the joystick. Only use for Track Follow.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : This is a list containing 'sep', 'x', 'y'.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`control_as_joystick(value)` : Use the joystick to control the robot. Only use for Collision Avoid.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : This is a list containing 'sep', 'x', 'y'.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_blocked()` : Save the block image file in the specified path. Only use for Collision Avoid. default save path "./collision_dataset/blocked".  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_free()` : Save the free image file in the specified path. Only use for Collision Avoid. default save path "./collision_dataset/free".  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_snapshot(directory)` : Save the image file in the specified path. Only use for Collision Avoid.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`directory` : Path to save image file.
<br/>


------------------
## Class Collision_Avoid
> The Collision_Avoid is a convolutional neural network class for obstacle recognition.  

The code to import the Collision_Avoid Class :   
```python
from pop.Pilot import Collision_Avoid 
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Collision_Avoid(camera)` : Collision_Avoid Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load_datasets(path=dataset_path)` : Load the previously collected dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path of pre-collected dataset. default path "./collision_dataset"  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=5, autosave=True)` : Train through the loaded dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Learning count.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`autosave` : Whether to automatically save after learning.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load_model(path=MODEL_PATH)` : Load the saved model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_model(path=MODEL_PATH)` : Save the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : The camera screen and model prediction values are displayed on the screen.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(value=None, callback=None)` : Output the predicted value of the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  
<br/>


------------------
## Class Object_Follow
> The Object_Follow is a convolutional neural network class for optimal object recognition.  

The code to import the Object_Follow Class :   
```python
from pop.Pilot import Object_Follow  
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Object_Follow(camera, classes_path=None)` : Object_Follow Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`classes_path` :   
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load_model(path=MODEL_PATH)` : Load the saved model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : Whether the execution result is expressed as a graphic element.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`detect(image=None, index=None, threshold=0.3, show=True, callback=None)` : Recognize objects with the loaded model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`image` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`index` : You can specify which objects are recognized. If you do not enter an index, results are returned for all recognizable objects.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`threshold` : Value that determines which index the detected object corresponds to.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`show` : Whether the execution result is expressed as a graphic element.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  
<br/>


------------------
## Class Track_Follow
> The Track_Follow is a neural network class designed with a convolutional neural network for track recognition.  

The code to import the Track_Follow Class :   
```python
from pop.Pilot import Track_Follow  
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Track_Follow(camera)` : Track_Follow Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load_datasets(path=dataset_path)` : Load the previously collected dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path of pre-collected dataset. default path "./track_dataset".  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`train(time=5, autosave=True)` : Train through the loaded dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : Learning count.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`autosave` : Whether to automatically save after learning.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`Load_model(path=MODEL_PATH)` : Load the saved model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_model(path=MODEL_PATH)` : Save the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : The camera screen and model prediction values are displayed on the screen.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(value=None, callback=None)` : Output the predicted value of the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  