Pop.Util is an easy and fast training library for robot control.  

------------------
## Function imshow


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`imshow(title, image, width=300, height=300, mode='BGR')` : Display image.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`title` : Image title.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`image` : Image file name.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : Width for show.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : Height for show.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mode` : Mode for show. ('BGR' or 'rgb').  
<br/>

* **Example**
~~~python
from pop.Util import imshow

~~~


------------------
## Function enable_imshow


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`enable_imshow()` : enable imshow method.  
<br/>

* **Example**
~~~python
from pop.Util import enable_imshow

~~~

------------------
## Function toMFCC


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`toMFCC(file_path, duration=1., rate=8000)` : Convert to MFCC data.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`file_path` : Path of the file that convert to MFCC data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` : Duration of the file.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rate` : Rate of the file.  
<br/>

* **Example**
~~~python
from pop.Util import toMFCC

~~~

------------------
## Function one_hot


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`one_hot(num, maxlen)` : one-hot encoding.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`num` : A Tensor of indices.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`maxlen` : A scalar defining the depth of the one hot dimension.  
<br/>

* **Example**
~~~python
from pop.Util import one_hot

~~~

------------------
## Function gstrmer


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`gstrmer(width=640, height=480, fps=30, flip=0)` : Framework used to access the camera.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : Camera width. default 640.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : Camera height. default 480.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`fps` : Frame per second. default 30.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`flip` : Image flip method. default 0.  
<br/>

* **Example**
~~~python
from pop.Util import gstrmer

~~~

------------------
## Function createIMG


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`createIMG(filename="img")` : Create image file.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`filename` : Name of the file.   
<br/>

* **Example**
~~~python
from pop.Util import createIMG

~~~