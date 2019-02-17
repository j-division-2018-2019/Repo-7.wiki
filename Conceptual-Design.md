## Lego object sorting Machine
### Black Box Representation

![blackbox](https://user-images.githubusercontent.com/47315088/52917091-48c56c00-330d-11e9-8e9d-123453d82763.png)



### Main functions of the system

1.Receive the input.

2.Sensing.

3.Sorting lego objects based on shapes and color.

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
6.| |Estimate the area| 

**SORTING LEGO OBJECTS**

Steps|User Actions| System Behavior
-|-|-|
1.| |Place Lego object in front of IR sensor.
2.| |Sense the Lego Object.
3.| |Start the conveyer belt.
4.| |Sort and Drop the Lego objects based on shape and color in the respective containers.


**NOTIFICATION**


Steps|User Actions|System Behavior
-|-|-|
1.| |Notify the process of completion.
2.| |Collect the Lego based on shapes and color |








### Functional Tree


![functional tree](https://user-images.githubusercontent.com/47315088/52916914-22063600-330b-11e9-9a4e-426425f417f1.png)




### Glass Box Representation 








### Morphological Chart

Alternative means of achieving the functions.

Function| Mean1| Mean2| Mean3
-|-|-|-|
1.Input Supply| AC supply|Battery|Bluetooth
2.Sorting of Lego objects| IR sensor TCS3400| IR sensor TCS3200|IR sensor TCS34715
3.Tranferring|Pick and place robot|Slidilng|Conveyer Belt
4.Collecting|Container(boxes)|Box with partitions  |Bowls 
5.Notification|Buzzer|Mobile Screen|LED Light

## Conceptual designs

### Design 1

### Design 2

### Design 3

### Design 4
