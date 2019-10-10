**Identified and Prioritised Objectives:**

1. Safety
2. Ease of use
3. Portability
4. Use of standard parts 
5. Cost

**Assign Weightage for the Stated Objectives**

| Objectives |  Weightage |
|-----|-----|
| Safety | 9|
| Ease of Use | 5|
| Portability | 3|
| Use of Standard Parts | 6|
| Cost | 2|

**PUGH Chart**

| Objectives | Design Idea 1 | Design Idea 2 | Design Idea 3 | Design Idea 4 |
| --- | --- | --- | --- | --- |
| Safety | +(+18)  |+9   |Datum   |-(-9)  |
| Ease of Use | +(+10)  |0   |Datum   |-(-5)   |
| Portability | +3  |-(-3)   |Datum   |-(-3)  |
| Use of Standard Parts |+6   |+6   |Datum   |+6   |
| Cost | -(-2)  |+2   | Datum  |+2   |
| + Score | 31  | 17  |  0 | 8 |
| -Score | -2  |   -3|  0 | -17  |
| Total |  29 |  14 |  0 |  -9 |

The Best Concept Design is **Design 1**

| Design Idea No. | Objective | Score Given | Justification |
| --- | --- | --- | --- |
|   | Safety |  18 | Slider mechanism suits for a robotic arm for both easier and faster movement |
| 1 | Ease of Use |  10 | Work done using manual mode and can be controlled remotely  |
|   | Portability | 3  |  It is stable with a proper base making it rugged and not loose portability factor on repeated usage. |
|   | Use of Standard Parts | 6  | Most of the parts are commonly used in mechanisms  |
|   | Cost | -2  | Maintenance cost is high as compared to the other designs  |

| Design Idea No. | Objective | Score Given | Justification |
| --- | --- | --- | --- |
|   | Safety |  9 | No manual work is needed  |
| 2 | Ease of Use | 0  | The expert only can operate this design as it consists of complicated mechanisms  |
|   | Portability |  -3 | This design cannot be shifted from one place to another easily as compared to other designs  |
|   | Use of Standard Parts | +6  | Standard parts like speed regulator,IR sensor,DC motors have been used   |
|   | Cost |  +2 |  Cost efficient |

| Design Idea No. | Objective | Score Given | Justification |
| --- | --- | --- | --- |
|   | Safety |  0 |  Datum |
| 3 | Ease of Use | 0  |  Datum |
|   | Portability | 0  | Datum  |
|   | Use of Standard Parts |  0 |  Datum |
|   | Cost | 0  |  Datum |

| Design Idea No. | Objective | Score Given | Justification |
| --- | --- | --- | --- |
|   | Safety | -9  |Not more safer because of one side loading and not stable|
| 4 | Ease of Use | -5  | It is more complicated and has more mechanisms|
|   | Portability | -3  |Requires more energy due to heavy weight transportation|
|   | Use of Standard Parts | 6  | More parts are commonly used in mechanism|
|   | Cost | 2  |Cost effective|

**Clusturing of Sub-Function and Functions:**

1.Instructions

2.loading

3.Un-loading

4.Data output

Functional Tree:

![](https://github.com/e-division-2019-2020-odd/Repo-01/blob/master/Slide1.JPG)

Component Hierarchy:

![](https://github.com/e-division-2019-2020-odd/Repo-01/blob/master/Untitled.jpg)

**System Interaction Details Table**

| Design | Interaction | Control Unit| Loading & Unloading Machine |
| --- | --- | --- | --- |
|   |   |   |   |
|  1 | Material |  0 | 0  |
|  | Data |  1 |  0 |
|   | Energy |  0 | 0  |
|   | Technical Arrangement |  0 | 0  |

Justification:
* Control unit sends input data in the form of wireless (Bluetooth) signals for actuation in response with locomotry unit.
* Display unit displays the total count of boxes in response to control data.



| Locomotive | Design | Interaction | Control Unit| Loading & Unloading Machine |
| ----- | ----- | ----- | ----- | ----- |
|   |   |   |   | |
| 2 | Data | 1  |  1 | |
|   | Material | 0  | 0 | |
|   | Energy | 0  |  1 | |
|   | Technical Arrangement | 0  |  1 | |



Justification:
* Locomotory unit responses the input data provided by control unit for actuation(Data).
* Locomotory unit sends data in response to load and unload the material/product(Data).
* Energy is transferred from locomotive to pick and place unit in order to achieve arm movement(Energy).
* **Loading and Unloading** is longitudinally aligned to locomotive unit.(Tech Arrangement).

Loading And Unloading 

| Design | Interaction | Control Unit| Loading & Unloading Machine |
| --- | --- | --- | --- |
|   |   |   |   |
| 3 | Data |  0 | 1  |
|   | Material | 0  | 0  |
|   | Energy | 0  |  1 |
|   | Technical Arrangement | 0  |  1 |

Justification:
* Loading and Unloading machine recives data to lift and place the product is response to locomotory unit (Data).
* Energy is transformed from locomotory to pick and place unit is order to complete arm movement.
* Lifting and placing (Robotic Arm) is longitudinally aligned to locomotive unit(Tech Arrangement).







