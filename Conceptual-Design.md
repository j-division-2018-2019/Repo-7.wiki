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
1.Communication|![kisspng-electrical-cable-wire-gauge-wired-communication-5b3aaad0b50d81 8339888015305714727416](https://user-images.githubusercontent.com/47315088/53118302-cfc74e00-3572-11e9-9ebf-f408ce4f12a5.jpg)|![c1304_17 - wi-fi](https://user-images.githubusercontent.com/47315088/53117650-63981a80-3571-11e9-816c-2b0481c7cc4c.jpg)|![gp30-demo-module](https://user-images.githubusercontent.com/47315088/53117744-9b9f5d80-3571-11e9-9801-9b788d102604.jpg)|Bluetooth
2.Sorting of Lego objects| ![ir sensor](https://user-images.githubusercontent.com/47315088/53117362-bc1ae800-3570-11e9-9800-d71ab2c28095.jpg)|![ultrasonic-sensor-500x500](https://user-images.githubusercontent.com/47315088/53118199-955db100-3572-11e9-870e-4cacfa1fa85a.jpg)|![ae235](https://user-images.githubusercontent.com/47315088/53117689-7f9bbc00-3571-11e9-91ab-b271ca39650e.jpg)
3.Transferring|![12463-8138974](https://user-images.githubusercontent.com/47315088/53117646-609d2a00-3571-11e9-83dd-70e3121e363a.jpg)|Sliding|![heavy-duty-conveyor-belt-system-500x500](https://user-images.githubusercontent.com/47315088/53117523-1ae06180-3571-11e9-8db4-564c2dff145f.jpg)
4.Collecting|![corrugated-container-boxes-500x500](https://user-images.githubusercontent.com/47315088/53117461-fab0a280-3570-11e9-93fc-e033d75a62d1.jpg)|![box-partitions-paperboard](https://user-images.githubusercontent.com/47315088/53117724-917d5f00-3571-11e9-9ca5-9eed3b540d12.png) |![guest_0530e572-27c2-4da1-89dd-eb66e88429f9](https://user-images.githubusercontent.com/47315088/53117738-98a46d00-3571-11e9-858e-9d7cc479b4a3.jpg)
5.Notification|![squishy-circuits_piezzo-buzzer](https://user-images.githubusercontent.com/47315088/53118013-2e3ffc80-3572-11e9-9be8-1169a16e19fd.jpg)|![samsung-j7-glass-500x500](https://user-images.githubusercontent.com/47315088/53118031-34ce7400-3572-11e9-9090-8adff2751f96.jpg)|![led-lights-4](https://user-images.githubusercontent.com/47315088/53118142-7c550000-3572-11e9-9a8e-768d93af26f4.jpg)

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

