#  Exercise 1: Electrical Circuits



##  Overview
This exercise provided a practical introduction to the fundamentals of electronics through hands-on experimentation with breadboards, LEDs, resistors, switches, potentiometers, and MOSFET transistors.

As my first time working directly with hardware, navigating breadboard paths initially felt unfamiliar. However, through iterative assembly, testing, and troubleshooting with a multimeter, I developed a solid grounding in how components regulate current, control voltage, and manipulate circuit behavior.

The workflow progressed from basic switch-operated loops to more advanced configurations, exploring transistor-based control and Pulse Width Modulation (PWM) for variable LED brightness. The following sections document the assembly process, empirical measurements, and core insights gained from each task.


---


###  Task 1 – LED Control Circuits

This task focused on engineering and evaluating basic LED control circuits using breadboard prototyping techniques. Through a series of progressive iterations, the circuit was modified by integrating a switch and a potentiometer to explore distinct methods of managing circuit continuity and LED brightness.

Additionally, the workflow involved analyzing voltage behavior across individual components and capturing electrical metrics with a multimeter to verify the practical relationships between resistance, current flow, and diode illumination.

###  Components Required
- Resistors: 100 Ω, 220 Ω, 1.0 kΩ, 4.7 kΩ
- Green LED
- 1 kΩ potentiometer
- 2-position switch
- Breadboard
- Set of male-male jumper wires


###  Task 1.1 - Simple LED Circuit

The objective of this task was to assemble a foundational series circuit using a green LED, resistors, a breadboard, and a 5V power supply to analyze how varying resistance values influence diode behavior. As my introduction to hardware prototyping, navigating the physical component placement and breadboard connections initially required meticulous observation and iterative experimentation. 

Once the circuit was successfully established according to the schematic, a multimeter was used to capture the voltage drop across both the resistor and the LED; systematically swapping the resistors then provided a direct, practical look at the relationship between electrical resistance, circuit voltage behavior, and visible LED brightness.

####  Circuit Setup

<img width="300" height="400" alt="Task 1 1" src="https://github.com/user-attachments/assets/365cd04a-1bb1-4ec8-a2ec-23f25847178b" />

###  Measurements

| Resistor R1 (Ω) | Measured V1 (V) | Measured VLED (V) |
|-----------------|-----------------|-------------------|
| 220             | 2.76            | 2.10              |
| 1000            | 2.45            | 2.53              |
| 4700            | 2.29            | 2.71              |

###  Observations
- The green LED successfully illuminated upon finalizing the circuit connections, confirming proper breadboard continuity.
- Testing various resistor values demonstrated that higher resistance limits current flow, directly causing a visible reduction in LED brightness.
- While the voltage drop across the resistors shifted dynamically with changing resistance values, the voltage across the LED remained comparatively stable.
- Capturing these metrics with a multimeter provided a concrete, practical understanding of Ohm's law and diode behavior, while building essential troubleshooting and measurement skills.


###  Task 1.2 – Switchable LED Circuit

The objective of this task was to extend the foundational LED circuit by integrating a two-position switch in series with the resistor and LED to control current flow. This configuration focused on analyzing how physical switches open and close electrical paths to modulate diode behavior.

During assembly, the circuit's functionality was verified by toggling the switch between its active and inactive states to observe the immediate impact on the LED. Furthermore, the physical orientation of the switch was reversed during testing to empirically confirm whether its direction influenced overall circuit operation.

####  Circuit Setup

<img width="300" height="400" alt="Task 1 2" src="https://github.com/user-attachments/assets/204812d7-938a-4fca-a320-c0b3e02d4137" />

###  Observations
- Closing the switch completed the electrical path and successfully illuminated the LED, while opening it interrupted the current flow and turned the diode off, clearly demonstrating how mechanical switches modulate circuit continuity.
- Reversing the physical orientation of the switch had no impact on functionality, confirming that it operates purely as a directional-independent mechanical contact to open or close the circuit.
- Engaging with this configuration provided a direct, practical validation of how maintaining or breaking a circuit path dictates individual component behavior.


###  Task 1.3 – Dimmable LED Circuit

The objective of this task was to integrate a 1 kΩ potentiometer into the existing circuit to analyze how variable resistance alters voltage distribution and modulates LED intensity. Following the provided schematic, the middle pin was configured as the wiper to establish a variable output voltage path.

Assembling this layout demanded careful attention to correct pin orientation to accurately map how changing resistance values would dictate circuit behavior. Once the architecture was verified, the potentiometer was rotated gradually, allowing for the direct tracking of shifting voltage metrics alongside the corresponding transition in LED brightness.

####  Circuit Setup

<img width="300" height="400" alt="Task 1 3" src="https://github.com/user-attachments/assets/cc9cea5a-0714-4317-a530-b1d7d6264822" />

###  Measurements

| LED Position | Measured VLED (V) | Measured V2 (V) |
|--------------|-------------------|-----------------|
| Full         | 2.97              | 2.99            |
| Dim          | 2.88              | 4.55            |
| OFF          | 0.37              | 4.58            |

###  Observations
- Rotating the potentiometer gradually transitioned the LED from full brightness to dim before turning it completely off, demonstrating how variable resistance directly regulates current flow.
- Increasing the resistance systematically restricted current and lowered the LED's intensity, with shifting voltage measurements across the circuit validating the relationship between resistance and voltage distribution.
- Engaging with this configuration provided a practical foundation in using potentiometers to achieve precise, analog-style control within electronic systems.

####  Demonstration

https://github.com/user-attachments/assets/0e08ca2e-6de7-4b52-b0a2-b69a115ee704


###  Task 2 – Transistor Switch Circuit

This task focused on controlling an LED strip by leveraging an N-channel MOSFET transistor and Pulse Width Modulation (PWM) techniques. The primary objective was to evaluate how transistors function as high-efficiency electronic switches and to analyze how PWM signals modulate perceived LED brightness.

Divided into two distinct subtasks, the exercise explored both binary transistor switching and dynamic dimming, allowing for a detailed observation of how switching frequencies and duty cycles interact to alter light intensity under varying configurations. Additionally, this work provided practical experience with MOSFET operation, standalone PWM generators, and external power supplies, while reinforcing the critical role of a unified common ground connection across independent electrical systems.

###  Components Required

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

The objective of this task was to analyze the operational principles of an N-channel MOSFET as an electronic switch by utilizing a low-voltage control signal to modulate a higher-power 12V LED strip. Following the technical schematic, the architecture was constructed using an IRLZ44N MOSFET, resistors, a manual switch, and independent external power supplies.

Unlike previous foundational loops, this configuration introduced transistor-driven switching, which required careful attention to pin configuration and the implementation of a unified common ground across distinct voltage levels. The MOSFET's gate terminal was tied to the 5V logic control path via the switch, while the drain and source terminals managed the isolated 12V load loop. Navigating the physical transistor terminals and validating the dual-circuit current paths required systematic troubleshooting and precise diagnostic mapping before achieving successful circuit operation.

####  Circuit Setup

<img width="300" height="400" alt="Task 2 1" src="https://github.com/user-attachments/assets/8583811d-bc04-4062-b846-60e72516c72f" />

###  Observations
- Toggling the control switch modulated the gate-to-source voltage ($V_{GS}$) of the MOSFET rather than directly interrupting the high-power load loop.
- Introducing a 5V logic signal to the gate terminal allowed the transistor to conduct current across the drain and source, successfully completing the isolated 12V circuit to power the LED strip.
- Removing this gate voltage immediately choked the current path, demonstrating how effectively a low-voltage control input can govern a high-power electronic system.
- Mapping the physical transistor terminals and establishing a proper common ground required rigorous troubleshooting initially, which ultimately validated the core principles of solid-state switching mechanics and system grounding protocols.


###  Task 2.2 – Dimmable LED Strip

The objective of this task was to analyze how Pulse Width Modulation (PWM) dynamically regulates the brightness of a 12V LED strip via an N-channel MOSFET, focusing specifically on the visual effects of varying duty cycles and switching frequencies. Constructed around an IRLZ44N transistor, a dedicated PWM signal generator, and an external power supply, this architecture transitioned the project from binary ON/OFF switching to precise dimming control.

The PWM generator, powered by a 5V USB board, delivered the control signal directly to the MOSFET's gate terminal, while the isolated 12V supply energized the LED load loop. Configuring the signal generator and mapping its outputs initially demanded systematic calibration and troubleshooting, ultimately providing an empirical understanding of how high-frequency switching translates into smooth, variable light intensity.

#### A) Duty Cycle Variation (D)

Maintaining the PWM generator at a fixed frequency of 90 Hz, the duty cycle was systematically adjusted to evaluate its direct impact on the perceived brightness of the LED strip.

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
- Incrementally increasing the duty cycle lengthened the active duration of each switching cycle, causing the LED strip's perceived brightness to scale smoothly from a faint glow to full intensity.
- Utilizing PWM for brightness control offered noticeably smoother transitions and higher efficiency than purely resistive dimming, as it rapidly cycles the LEDs between full-on and full-off states rather than expending energy to drop voltage through a resistor. 
- Modulating this on-to-off time ratio effectively demonstrated how pulse-width modulation delivers highly efficient analog-style control over high-power electronic components.  


#### B) Frequency Variation (f)

With the duty cycle held constant at 50%, the PWM frequency was systematically varied to observe and evaluate the resulting switching behavior of the LED strip.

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
- Lower switching frequencies produced visible blinking because the transition speed between the active and inactive states fell within the detectable threshold of human visual perception.
- Increasing the frequency caused the rapid switching to outpace human visual processing, blending the pulses together and causing the LED strip to appear continuously illuminated.  
- Eliminating the flickering effect entirely at higher frequencies demonstrated the critical role that switching frequency plays in maintaining perceived light stability.
- Analyzing these distinct thresholds provided a clear, practical understanding of how frequency choice directly interacts with human persistence of vision in pulse-width modulation systems.


---


##  Conclusion
This initial hands-on electronics exercise built my confidence in assembling, analyzing, and debugging breadboard circuits. Step-by-step troubleshooting and multimeter measurements bridged the gap between theory and practice, clarifying voltage distribution and current flow. Key takeaways included observing how adjustments to resistance, switching, duty cycle, and frequency directly affect LED behavior. Furthermore, the transistor and PWM tasks clearly demonstrated how low-voltage signals efficiently control higher-power devices, providing a strong foundation for practical electronic prototyping.



---
