## Lego object sorting Machine
### Black Box Representation

![blackbox](https://user-images.githubusercontent.com/47315088/52917091-48c56c00-330d-11e9-8e9d-123453d82763.png)



### Main functions of the system

1.Receive the input power supply.

2.Receive the lego objects to be sorted.

3.Sensing.

4.Sorting lego objects based on shapes and color.

4.Indicating the completion of the process.


### User Interaction-System Behavior

**RECIEVING INPUT**

Steps | User Actions | System Behaviour|
-|-|-|
1.|Place Lego object| |
2.| |Receive Lego object
3.|Input Shape and Color|
4.| |Accept Shape and Color
5.| |Sense the Lego object|

**SORTING LEGO OBJECTS**

Steps|User Actions| System Behavior
-|-|-|
1.| |Place Lego object in front of IR sensor.
2.| |Sense the Lego Object.
3.| |Start the conveyor belt.
4.| |Sort and Drop the Lego objects based on shape and color in the respective containers.


**NOTIFICATION**


Steps|User Actions|System Behavior
-|-|-|
1.| |Notify the process of completion.
2.| |Collect the Lego based on shapes and color |








### Functional Tree


![screenshot 1](https://user-images.githubusercontent.com/47315088/52950422-1b2c0180-33a5-11e9-8894-12e62da1a4a8.png)




### Glass Box Representation 







![screenshot 15](https://user-images.githubusercontent.com/47315088/53117237-72ca9880-3570-11e9-8b48-ddeefb6f058e.png)


### Morphological Chart

Alternative means of achieving the functions.

Function| Mean1| Mean2| Mean3
-|-|-|-|
1.Communication| Wired|Wi-Fi|Module|Bluetooth
2.Sorting of Lego objects| ![ir sensor](https://user-images.githubusercontent.com/47315088/53117362-bc1ae800-3570-11e9-9800-d71ab2c28095.jpg)
| Ultrasonic Sensor|Switch
3.Transferring|Pick and place robot|Sliding|Conveyor Belt
4.Collecting|Container(boxes)|Box with partitions  |Bowls 
5.Notification|Buzzer|Mobile Screen|LED Light

## Conceptual designs

### Design 1
color sorting machine

![color sorter](https://user-images.githubusercontent.com/47315088/52955286-46691d80-33b2-11e9-9dda-667f6598207c.jpg)

In the above design we will place the object in the funnel after which object will be sensed by IR sensor .
Then object will be sorted based on color in the respective containers with the help of sliding mechanism.

### Design 2


![xjdvy4kjqcgttcdls9nctf89](https://user-images.githubusercontent.com/47315088/52955680-47e71580-33b3-11e9-8895-e16178e875ee.jpg)

### Design 3

![conveyor 2](https://user-images.githubusercontent.com/47315088/52959707-e166f500-33bc-11e9-825a-4ee287753d2c.jpg)
The lego object will be placed inside the collector and on to the conveyor belt ,sensors are placed at the sides of the conveyor belt and the object are been sorted based on color and shapes and will be dropped in respective boxes.


### Design 4


![new doc 2019-02-18 20 54 42](https://user-images.githubusercontent.com/47315088/52960868-b0d48a80-33bf-11e9-882f-b6b0392645e7.jpg)
In the above design with the help of gravitational slide we will place the object on conveyor belt.
Then the object will be placed on a platform which is placed under IR sensor.
IR sensor will sense the object.
After this pick and place hand will place the object according to color and shape.

