-----------
# Pop

The code to import the whole of Pop Library:
```python
from pop import *
```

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

    * `load()` :   
    * `show()` : display camera image  
    * `stop()` : stop display camera image  
<br/>


-----------
# Pop.AI

Pop.AI is easy and fast educational Library for artificial intelligence. This Library supports Linear Regression, Logistic Regression, Perceptron, Artificial Neural Network(ANN), Deep Neural Network(DNN), Convolutional Neural Network(CNN) and Deep Q-Network(DQN). In addition, it provides functions such as face detection, pose estimation using a camera.


------------------
## Class Linear_Regression
> A simple Linear Regression class for one to one datasets.  

The code to import the Linear_Regression Class : 
```python
from pop.AI import Linear_Regression
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Linear_Regression(restore=False, ckpt_name="linear_regression_models")` : Linear Regression Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`X_data` : Input data for training and prediction. It must be a 1-Dimensional Array. (ex, [0, 1, 2, 3])  
&nbsp;&nbsp;&nbsp;&nbsp;`Y_data` : Result data for training and prediction. It must be a 1-Dimensional Array. (ex, [0, 2, 4, 6])  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, print_every=10)` : Train datasets as Linear Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None)` : Predict as trained Linear Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save(path=None)` : Save current model of this object.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load(path=None)` : Load a model in path.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  

------------------------
## Class Logistic_Regression
> A simple Logistic Regression class for many to one datasets. Inherited Linear_Regression class.  

The code to import the Logistic_Regression Class : 
```python
from pop.AI import Logistic_Regression
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Logistic_Regression(input_size=1, restore=False, ckpt_name="logistic_regression_models")` : Logistic Regression Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`loss_function(y_true, y_pred)` : loss_function.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`y_true` : Ground truth.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`y_pred` : Prediction.  

------------------
## Class Perceptron
> A simple Perceptron class for many to many datasets.  

The code to import the Perceptron Class : 
```python
from pop.AI import Perceptron
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Perceptron(input_size, output_size=1, restore=False, ckpt_name="Perceptron_models", softmax=True, activation_function=None)` : Perceptron Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`activation_function` : Activation function when 'softmax' parameter is False.  

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`X_data` : Input data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0, 1], [3, 2] ])  
&nbsp;&nbsp;&nbsp;&nbsp;`Y_data` : Result data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0], [1] ])  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, print_every=10)` : Train datasets as Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None)` : Predict as trained Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save(path=None)` : Save current model of this object.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load(path=None)` : Load a model in path.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  

------------------------
## Class ANN
> A simple Artifitial Neural Network class for many to many datasets. Inherited Perceptron.  

The code to import the ANN Class : 
```python
from pop.AI import ANN
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`ANN(input_size, hidden_size=10, output_size=1, restore=False, ckpt_name="ANN_models", softmax=True)` : Artifitial Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

------------------------
## Class DNN
> A simple Deep Neural Network class for many to many datasets. Inherited ANN.  

The code to import the DNN Class : 
```python
from pop.AI import DNN
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DNN(input_size, hidden_size=10, output_size=1, layer_level=3, restore=False, ckpt_name="DNN_models", softmax=True)` : Deep Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

------------------------
## Class CNN
> A simple Convolutional Neural Network class for many to many datasets. Inherited DNN.  

The code to import the CNN Class : 
```python
from pop.AI import CNN
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`CNN(input_size=[28,28], input_level=1, kernel_size=[3,3], kernel_count=32, strides=[1,1], hidden_size=128, output_size=1, conv_level=2, layer_level=1, restore=False, ckpt_name="CNN_models", softmax=True)` : Convolutional Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_level` : Color. (RGB: 3, BW: 1)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`kernel_size` : Size of kernel.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`kernel_count` : Number of kernels.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`strides` : Value of strides.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`conv_level` : Number of convolutional layers.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`X_data` : Input data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0, 1], [3, 2] ])  
&nbsp;&nbsp;&nbsp;&nbsp;`Y_data` : Result data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0], [1] ])  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, batch=500, print_every=10)` : Train datasets as Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`batch` : The number of consecutive elements of the dataset to combine in a single batch.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=X_data, show=True)` : Predict as trained Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`show` : Showing Image data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load_MNIST()` : Load dataset of MNIST and input them into X_data, Y_data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show_img(input)` : Show an image.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input` : Image data to show. It must be a 3-Dimensional Array.  

------------------------
## Class RNN
> A simple Recurrent Neural Network class for many to many datasets. Inherited ANN.  

The code to import the RNN Class : 
```python
from pop.AI import RNN
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`RNN(input_size, hidden_size=64, output_size=1, layer_level=1, restore=False, ckpt_name="RNN_models", softmax=False)` : Convolutional Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, batch=500, print_every=10)` : Train datasets as Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`batch` : The number of consecutive elements of the dataset to combine in a single batch.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None)` : Predict as trained Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  

------------------------
## Class DQN
> A simple Deep Q-Network class. Inherited DQN.  

The code to import the DQN Class : 
```python
from pop.AI import DQN
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DQN(state_size, hidden_size=5, output_size=1, layer_level=1, restore=False, ckpt_name="DQN_models", softmax=True)` : Deep Q-Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`state_size` : Size of state data. Input the size of the lowest dimension.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(states, rewards, actions, times=1)` : Adjust the agent's weight.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`states` : Current state.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rewards` : Rewards for action.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`action` : Options that the agent can take.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs, boolen=True)` : Predict the agent's behavior with current state.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Current states.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`boolean` : Type of return value.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`process_rewards()` :   


------------------------
## Class FaceNet
> The FaceNet is a convolutional neural network class for face detection.  

The code to import the FaceNet Class : 
```python
from pop.AI import FaceNet 
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`FaceNet(path=None)` : FaceNet Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`regist(label, data, cropped=True)` : Register the face.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`label` : Name to display when a face is detected.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`data` : Face image data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cropped` : Whether the face image is cropped. When this is False, find the face automatically and crop it.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs, cropped=True)` : Compare a detected face with a registered face.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data with face.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cropped` : Whether the face image is cropped. When this is False, find the face automatically and crop it.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`create_model()` :   

------------------------
## Class Pose_Estimation
> The Pose_Estimation is a convolutional neural network class for optimal pose estimation.  

The code to import the Pose_Estimation Class : 
```python
from pop.AI import Pose_Estimation 
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Pose_Estimation(camera)` : Pose_Estimation Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera object.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`detect(value=None)` : Estimate pose with the loaded model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : Whether or not to express results in graphic.  

-----------
# Pop.Dataset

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
<br/>


-----------
# Pop.Util

Pop.Util is an easy and fast training library for robot control.  

------------------
## Function imshow

The code to use the imshow method :   
```python
from pop.Util import imshow
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`imshow(title, image, width=300, height=300, mode='BGR')` : Display image.  

&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`title` : Image title.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`image` : Image file name.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : Width for show.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : hHight for show.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mode` : Mode for show. ('BGR' or 'rgb').  
<br/>

------------------
## Function enable_imshow

The code to use the enable_imshow method :   
```python
from pop.Util import enable_imshow
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`enable_imshow()` : enable imshow method.  
<br/>

------------------
## Function toMFCC

The code to use the toMFCC method :   
```python
from pop.Util import toMFCC
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`toMFCC(file_path, duration=1., rate=8000)` : Convert to MFCC data.  

&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`file_path` : Path of the file that convert to MFCC data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` : Duration of the file.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rate` : Rate of the file.  
<br/>

------------------
## Function one_hot

The code to use the one_hot method :   
```python
from pop.Util import one_hot
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`one_hot(num, maxlen)` : one-hot encoding.  

&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`num` : A Tensor of indices.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`maxlen` : A scalar defining the depth of the one hot dimension.  
<br/>

------------------
## Function gstrmer

The code to use the gstrmer method :   
```python
from pop.Util import gstrmer
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`gstrmer(width=640, height=480, fps=30, flip=0)` : Framework used to access the camera.  

&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : Camera width. default 640.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : Camera height. default 480.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`fps` : Frame per second. default 30.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`flip` : Image flip method. default 0.  
<br/>

------------------
## Function createIMG

The code to use the createIMG method :   
```python
from pop.Util import createIMG
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`createIMG(filename="img")` : Create image file.  

&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`filename` : Name of the file.   
<br/>


-----------
# Pop.ROS

Pop.ROS is an easy and fast training library for robot control.  

------------------
## Class SLAM

The code to use the SLAM method :   
```python
from pop.ROS import SLAM
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`SLAM()` :   
<br/>

------------------
## Class Dynamic_Window_Approach

The code to use the Dynamic_Window_Approach method :   
```python
from pop.ROS import Dynamic_Window_Approach
```

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Dynamic_Window_Approach(car_width=None, car_length=None, speed=0.2, map_size=(2048,2048), resolution=20)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`car_width` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`car_length` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`map_size` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`resolution` :    

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`destination` :   

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`circular_mask(size, center, min_radius, max_radius, distance=1, forward=True)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`size` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`center` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`min_radius` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`max_radius` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`distance` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`forward` :    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`range_mask(size, center, radius, coord, theta, distance=1, forward=True, right=True)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`size` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`center` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`radius` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`coord` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`theta` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`distance` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`forward` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`right` :    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`path_mask(pose, direction, steer, distance, size, forward=True)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pose` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`direction` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`steer` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`distance` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`size` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`forward` :    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`check_collision(bin_map, pose, direction, steer, distance, forward=True)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bin_map` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pose` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`direction` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`steer` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`distance` :    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`forward` :    
<br/>