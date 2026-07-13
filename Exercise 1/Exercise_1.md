#  Exercise 1: Electrical Circuits



##  Overview
This exercise introduced the basic concepts of electronic circuits through a series of practical breadboard activities. Using components such as LEDs, resistors, switches, potentiometers, and a MOSFET, I assembled different circuits and observed how each component affected their operation.

Throughout the exercise, I used a multimeter to record voltage measurements and compare the behaviour of the circuits under different conditions. The later tasks also introduced PWM control and the use of a MOSFET to operate an LED strip.

Overall, this exercise gave me my first hands-on experience with assembling, testing, and troubleshooting simple electronic circuits, helping me better understand the relationship between circuit components and their behaviour.


---


###  Task 1 – LED Control Circuits

This task introduced the basics of building and testing simple LED circuits on a breadboard. By using resistors, a switch, and a potentiometer, I observed how different components affected the behaviour and brightness of the LED.

Throughout the exercise, I assembled each circuit according to the provided schematic and used a multimeter to measure the voltages at different points. These activities helped me better understand the relationship between resistance, voltage, and LED operation.

###  Components Used
- Resistors: 100 Ω, 220 Ω, 1.0 kΩ, 4.7 kΩ
- Green LED
- 1 kΩ potentiometer
- 2-position switch
- Breadboard
- Set of male-male jumper wires


###  Task 1.1 - Simple LED Circuit

This task introduced a basic series circuit using a green LED, resistors, a breadboard, and a 5 V power supply. The circuit was assembled according to the provided schematic, and voltage measurements were taken with a multimeter while changing the resistor values. This allowed me to observe how different resistances affected the LED and the measured voltages across the circuit.

####  Circuit Setup

<img width="300" height="400" alt="Task 1 1" src="https://github.com/user-attachments/assets/365cd04a-1bb1-4ec8-a2ec-23f25847178b" />

###  Measurements

| Resistor R1 (Ω) | Measured V1 (V) | Measured VLED (V) |
|-----------------|-----------------|-------------------|
| 220             | 2.76            | 2.10              |
| 1000            | 2.45            | 2.53              |
| 4700            | 2.29            | 2.71              |

###  Observations
- The LED illuminated once the circuit was assembled correctly.
- Increasing the resistance reduced the LED's brightness.
- The voltage measurements changed with different resistor values, showing how resistance affects the circuit.
- Using the multimeter helped me better understand the relationship between resistance, voltage, and LED behaviour.


###  Task 1.2 – Switchable LED Circuit

This task extended the basic LED circuit by adding a two-position switch to control the flow of current. The circuit was assembled according to the provided schematic, and the switch was used to turn the LED on and off. I also tested the switch in different orientations to observe whether its position affected the operation of the circuit.

####  Circuit Setup

<img width="300" height="400" alt="Task 1 2" src="https://github.com/user-attachments/assets/204812d7-938a-4fca-a320-c0b3e02d4137" />

###  Observations
- Closing the switch completed the circuit and turned the LED on, while opening the switch turned it off.
- Reversing the orientation of the switch did not affect how the circuit operated.
- This task helped me understand how a switch controls the flow of current by opening and closing the circuit.


###  Task 1.3 – Dimmable LED Circuit

This task introduced a 1 kΩ potentiometer into the LED circuit to observe how changing the resistance affected the LED's brightness. After assembling the circuit according to the provided schematic, I rotated the potentiometer while recording the voltage measurements with a multimeter. This allowed me to compare the measured values with the changes in the LED's brightness.

####  Circuit Setup

<img width="300" height="400" alt="Task 1 3" src="https://github.com/user-attachments/assets/cc9cea5a-0714-4317-a530-b1d7d6264822" />

###  Measurements

| LED Position | Measured VLED (V) | Measured V2 (V) |
|--------------|-------------------|-----------------|
| Full         | 2.97              | 2.99            |
| Dim          | 2.88              | 4.55            |
| OFF          | 0.37              | 4.58            |

###  Observations
- Rotating the potentiometer gradually changed the brightness of the LED.
- The measured voltages changed as the potentiometer was adjusted, showing how the circuit responded to different resistance values.
- This task helped me understand how a potentiometer can be used to vary the behaviour of a simple LED circuit.

####  Demonstration

https://github.com/user-attachments/assets/0e08ca2e-6de7-4b52-b0a2-b69a115ee704


###  Task 2 – Transistor Switch Circuit

This task introduced the use of a MOSFET to control a 12 V LED strip using a lower-voltage control signal. It also introduced Pulse Width Modulation (PWM), allowing the LED strip to be switched on and off and its brightness to be adjusted under different settings. These activities helped me understand how transistors can be used to control electronic devices in practical circuits.

###  Components Used
- Resistors: 100 Ω, 10 kΩ
- PWM Signal Generator + cable
- Power-supply USB module
- NPN MOSFET IRLZ44N
- 2-position switch
- 12V LED Strip
- Breadboard
- Set of male-male jumper wires
- Few male-female jumper wires


###  Task 2.1 - Switchable LED Strip

This task focused on using a MOSFET to control a 12 V LED strip with a low-voltage control signal. The circuit was assembled according to the provided schematic using a MOSFET, resistors, a switch, and separate power supplies. During the activity, I observed how operating the switch affected the LED strip and became familiar with the basic connections required for the circuit to function.

####  Circuit Setup

<img width="300" height="400" alt="Task 2 1" src="https://github.com/user-attachments/assets/8583811d-bc04-4062-b846-60e72516c72f" />

###  Observations
- Turning the switch on caused the LED strip to light up, while turning it off switched the LED strip off.
- The MOSFET allowed the LED strip to be controlled using the switch without connecting the switch directly to the LED strip.
- This task introduced me to using a MOSFET in a simple switching circuit and helped me understand its role in controlling the LED strip.


###  Task 2.2 – Dimmable LED Strip

This task introduced Pulse Width Modulation (PWM) to control the brightness of a 12 V LED strip using a MOSFET. By changing the duty cycle and frequency of the PWM signal, I observed how these settings affected the appearance of the LED strip under different operating conditions.

#### A) Duty Cycle Variation (D)

The PWM frequency was kept constant while the duty cycle was adjusted to observe how it affected the brightness of the LED strip.

#####  Circuit Setup

#####  a) For D=2%

<img width="300" height="400" alt="Task 2 2 Aa)" src="https://github.com/user-attachments/assets/aa1e2a1f-fa4c-4285-b2ce-be41263dad4a" />

#####  b) For D=15%

<img width="300" height="400" alt="Task 2 2 Ab)" src="https://github.com/user-attachments/assets/8872b7fc-b08c-4633-ad18-40035f5b5905" />

#####  c) For D=40%

<img width="300" height="400" alt="Task 2 2 Ac)" src="https://github.com/user-attachments/assets/c5ebd166-49f0-493e-9139-c8499980fce1" />

#####  d) For D=75%

<img width="300" height="400" alt="Task 2 2 Ad)" src="https://github.com/user-attachments/assets/668ea323-836a-4796-a504-7707d8a58781" />

#####  e) For D=100%

<img width="300" height="400" alt="Task 2 2 Ae)" src="https://github.com/user-attachments/assets/d22e9e0e-c591-434f-be32-0c35fa031a51" />

####  Observations
- Increasing the duty cycle made the LED strip appear brighter.
- Lower duty cycle values produced a dimmer LED strip, while higher values increased the brightness.
- This task demonstrated how changing the duty cycle affects the amount of time the LED remains on during each cycle, which changes its perceived brightness.


#### B) Frequency Variation (f)

With the duty cycle kept constant at 50%, the PWM frequency was changed to observe how it affected the appearance of the LED strip. By comparing the LED strip at different frequencies, I was able to observe the visible changes in its behaviour.

#####  Circuit Setup

#####  a) For f=5Hz

https://github.com/user-attachments/assets/535b981b-41b7-46a3-b9cc-9ef392be0bcf

#####  b) For f=25Hz

https://github.com/user-attachments/assets/c7f1d898-b02a-4aea-abdb-0c845ad0c07c

#####  c) For f=45Hz

https://github.com/user-attachments/assets/9359d24f-8974-43af-99d5-4b2e6e588a12

#####  d) For f=100Hz

https://github.com/user-attachments/assets/03f0c349-83cb-4cad-812d-e6dab6092ea7

####  Observations
- At lower frequencies, the LED strip visibly flickered.
- As the frequency increased, the flickering became less noticeable and the LED appeared to remain continuously illuminated.
- This task helped me understand how changing the PWM frequency affects the way the human eye perceives the light from the LED strip.


---


##  Conclusion
This exercise gave me my first practical experience with assembling and testing electronic circuits on a breadboard. By building different circuits and taking voltage measurements with a multimeter, I gained a better understanding of how components such as resistors, switches, potentiometers, and MOSFETs affect circuit behaviour.

Working through each task also improved my confidence in reading circuit diagrams, assembling components correctly, and troubleshooting simple circuits when they did not work as expected. Overall, this exercise provided a solid introduction to basic electronic circuits and practical laboratory work.



---
