# RailSafe CAN

## Dual-ECU Smart Railway Level Crossing Gate with Train Detection and Alert System

RailSafe CAN is an embedded-systems prototype that automates a railway
level-crossing gate using **two LPC2129 (ARM7) microcontrollers**
communicating over a **CAN (Controller Area Network) bus**.

The system uses **two IR obstacle sensors only** to detect train entry
and exit. It does not use an ultrasonic sensor.

### Key Features

-   Train entry detection using IR1.
-   Train exit detection using IR2.
-   Two-ECU architecture with CAN communication.
-   Automatic gate control using a servo motor.
-   Red/green warning signal LEDs and a buzzer.
-   LCD dashboard for train and gate status.
-   Train counter to support more than one train in the detection
    sequence.
-   Fail-safe response when valid CAN communication is lost.

------------------------------------------------------------------------

## 1. System Architecture

The project is divided into two control units.

### ECU1 -- Train Detection and Dashboard Unit

ECU1 monitors the two IR sensors, maintains the train count, updates the
LCD dashboard and sends train information to ECU2 through CAN.

  -----------------------------------------------------------------------
  Input / Output                      Function
  ----------------------------------- -----------------------------------
  IR1                                 Detects a train entering the
                                      crossing approach

  IR2                                 Detects a train leaving the
                                      crossing

  LCD                                 Displays train state, train count,
                                      gate state and CAN link status

  CAN                                 Sends train status to ECU2 and
                                      receives gate status
  -----------------------------------------------------------------------

### ECU2 -- Gate and Signal Control Unit

ECU2 receives train status from ECU1 and controls the crossing gate and
warning devices.

  Output        Function
  ------------- ----------------------------------------------------------
  Servo motor   Opens and closes the model railway gate
  Red LED       Indicates that the gate is closed / train is approaching
  Green LED     Indicates that the crossing is clear
  Buzzer        Provides an audible warning
  CAN           Receives train status and sends gate status to ECU1

### CAN Communication

The two LPC2129 controllers communicate through CAN transceivers
(TJA1050).

-   CAN-H connects to CAN-H.
-   CAN-L connects to CAN-L.
-   Both ECU boards share a common ground.
-   Use 120 Ω termination at each physical end of the CAN bus.
-   The project document specifies CAN 2.0A with 11-bit identifiers and
    a 1 Mbps bus rate. Ensure both ECUs use matching CAN bit-timing
    settings.

------------------------------------------------------------------------

## 2. Working Principle

1.  On startup, the system initializes the IR sensors, LCD, CAN
    peripherals and gate-control outputs.
2.  When a train reaches **IR1**, ECU1 detects the entry and increments
    the train counter.
3.  ECU1 updates the train state and transmits the information to ECU2
    through CAN.
4.  ECU2 activates the warning indication using the red LED and buzzer,
    then closes the gate using the servo motor according to the
    programmed warning sequence.
5.  While a train is passing through the crossing, the gate remains
    closed.
6.  When the train reaches **IR2**, ECU1 detects the exit and decrements
    the train counter.
7.  The gate is allowed to reopen only when the train counter reaches
    zero and the programmed clearance condition is satisfied.
8.  ECU2 opens the gate, turns on the green LED and switches off the
    buzzer.
9.  If valid train-status CAN messages are not received within the
    configured timeout, ECU2 enters its configured safe state.

**Important:** IR1 is the entry sensor and IR2 is the exit sensor.
Correct sensor placement and direction of train movement are necessary
for the entry/exit counting logic to work correctly.

------------------------------------------------------------------------

## 3. Train Detection Logic

  -----------------------------------------------------------------------
  Sensor event                        ECU1 action
  ----------------------------------- -----------------------------------
  IR1 detects a train                 Increment train count

  IR2 detects a train                 Decrement train count if the count
                                      is greater than zero

  Train count is greater than zero    Keep the crossing in a
                                      train-present state

  Train count becomes zero            Apply the programmed clearance
                                      delay, then report the crossing as
                                      clear
  -----------------------------------------------------------------------

Sensor inputs should be debounced in software to reduce false detections
caused by noise or unstable sensor readings.

------------------------------------------------------------------------

## 4. CAN Message Design

The project design defines the following CAN messages. The payload
layout should be kept consistent in both ECU programs.

  -----------------------------------------------------------------------------
  CAN ID        Message          Direction                   DLC Payload
  ------------- ---------------- ------------- ----------------- --------------
  `0x100`       `TRAIN_STATUS`   ECU1 → ECU2                   4 Byte 0: train
                                                                 state; Byte 1:
                                                                 train count;
                                                                 Byte 2:
                                                                 reserved (no
                                                                 distance
                                                                 sensor is
                                                                 used); Byte 3:
                                                                 alive counter

  `0x200`       `GATE_STATUS`    ECU2 → ECU1                   4 Byte 0: gate
                                                                 state; Byte 1:
                                                                 signal state;
                                                                 Byte 2: buzzer
                                                                 state; Byte 3:
                                                                 alive counter

  `0x7FF`       `EMERGENCY`      Either ECU                    1 Byte 0: `0xFF`
                                                                 requests the
                                                                 safe
                                                                 gate/warning
                                                                 state, if
                                                                 implemented
  -----------------------------------------------------------------------------

Suggested train-state values from the project design:

    Value State
  ------- -------------
        0 Clear
        1 Approaching
        2 On crossing
        3 Cleared

Suggested gate-state values:

    Value State
  ------- ---------# RailSafe CAN

## Dual-ECU Smart Railway Level Crossing Gate with Train Detection and Alert System

RailSafe CAN is an embedded-systems prototype that automates a railway
level-crossing gate using **two LPC2129 (ARM7) microcontrollers**
communicating over a **CAN (Controller Area Network) bus**.

The system uses **two IR obstacle sensors only** to detect train entry
and exit. It does not use an ultrasonic sensor.

### Key Features

-   Train entry detection using IR1.
-   Train exit detection using IR2.
-   Two-ECU architecture with CAN communication.
-   Automatic gate control using a servo motor.
-   Red/green warning signal LEDs and a buzzer.
-   LCD dashboard for train and gate status.
-   Train counter to support more than one train in the detection
    sequence.
-   Fail-safe response when valid CAN communication is lost.

------------------------------------------------------------------------

## 1. System Architecture

The project is divided into two control units.

### ECU1 -- Train Detection and Dashboard Unit

ECU1 monitors the two IR sensors, maintains the train count, updates the
LCD dashboard and sends train information to ECU2 through CAN.

  -----------------------------------------------------------------------
  Input / Output                      Function
  ----------------------------------- -----------------------------------
  IR1                                 Detects a train entering the
                                      crossing approach

  IR2                                 Detects a train leaving the
                                      crossing

  LCD                                 Displays train state, train count,
                                      gate state and CAN link status

  CAN                                 Sends train status to ECU2 and
                                      receives gate status
  -----------------------------------------------------------------------

### ECU2 -- Gate and Signal Control Unit

ECU2 receives train status from ECU1 and controls the crossing gate and
warning devices.

  Output        Function
  ------------- ----------------------------------------------------------
  Servo motor   Opens and closes the model railway gate
  Red LED       Indicates that the gate is closed / train is approaching
  Green LED     Indicates that the crossing is clear
  Buzzer        Provides an audible warning
  CAN           Receives train status and sends gate status to ECU1

### CAN Communication

The two LPC2129 controllers communicate through CAN transceivers
(TJA1050).

-   CAN-H connects to CAN-H.
-   CAN-L connects to CAN-L.
-   Both ECU boards share a common ground.
-   Use 120 Ω termination at each physical end of the CAN bus.
-   The project document specifies CAN 2.0A with 11-bit identifiers and
    a 1 Mbps bus rate. Ensure both ECUs use matching CAN bit-timing
    settings.

------------------------------------------------------------------------

## 2. Working Principle

1.  On startup, the system initializes the IR sensors, LCD, CAN
    peripherals and gate-control outputs.
2.  When a train reaches **IR1**, ECU1 detects the entry and increments
    the train counter.
3.  ECU1 updates the train state and transmits the information to ECU2
    through CAN.
4.  ECU2 activates the warning indication using the red LED and buzzer,
    then closes the gate using the servo motor according to the
    programmed warning sequence.
5.  While a train is passing through the crossing, the gate remains
    closed.
6.  When the train reaches **IR2**, ECU1 detects the exit and decrements
    the train counter.
7.  The gate is allowed to reopen only when the train counter reaches
    zero and the programmed clearance condition is satisfied.
8.  ECU2 opens the gate, turns on the green LED and switches off the
    buzzer.
9.  If valid train-status CAN messages are not received within the
    configured timeout, ECU2 enters its configured safe state.

**Important:** IR1 is the entry sensor and IR2 is the exit sensor.
Correct sensor placement and direction of train movement are necessary
for the entry/exit counting logic to work correctly.

------------------------------------------------------------------------

## 3. Train Detection Logic

  -----------------------------------------------------------------------
  Sensor event                        ECU1 action
  ----------------------------------- -----------------------------------
  IR1 detects a train                 Increment train count

  IR2 detects a train                 Decrement train count if the count
                                      is greater than zero

  Train count is greater than zero    Keep the crossing in a
                                      train-present state

  Train count becomes zero            Apply the programmed clearance
                                      delay, then report the crossing as
                                      clear
  -----------------------------------------------------------------------

Sensor inputs should be debounced in software to reduce false detections
caused by noise or unstable sensor readings.

------------------------------------------------------------------------

## 4. CAN Message Design

The project design defines the following CAN messages. The payload
layout should be kept consistent in both ECU programs.

  -----------------------------------------------------------------------------
  CAN ID        Message          Direction                   DLC Payload
  ------------- ---------------- ------------- ----------------- --------------
  `0x100`       `TRAIN_STATUS`   ECU1 → ECU2                   4 Byte 0: train
                                                                 state; Byte 1:
                                                                 train count;
                                                                 Byte 2:
                                                                 reserved (no
                                                                 distance
                                                                 sensor is
                                                                 used); Byte 3:
                                                                 alive counter

  `0x200`       `GATE_STATUS`    ECU2 → ECU1                   4 Byte 0: gate
                                                                 state; Byte 1:
                                                                 signal state;
                                                                 Byte 2: buzzer
                                                                 state; Byte 3:
                                                                 alive counter

  `0x7FF`       `EMERGENCY`      Either ECU                    1 Byte 0: `0xFF`
                                                                 requests the
                                                                 safe
                                                                 gate/warning
                                                                 state, if
                                                                 implemented
  -----------------------------------------------------------------------------

Suggested train-state values from the project design:

    Value State
  ------- -------------
        0 Clear
        1 Approaching
        2 On crossing
        3 Cleared

Suggested gate-state values:

    Value State
  ------- ---------
        0 Open
        1 Closing
        2 Closed
        3 Opening

The alive counter can be incremented with each periodic status message
so that the receiving ECU can monitor message updates.

------------------------------------------------------------------------

## 5. Fail-Safe Behaviour

The intended fail-safe behaviour is:

-   ECU2 monitors the arrival of valid `TRAIN_STATUS` messages.
-   If no valid train-status message is received within the configured
    timeout (the design document specifies 500 ms), ECU2 enters the safe
    state.
-   The safe state is: gate closed, red warning LED on and buzzer on.
-   The gate must not reopen while the train count indicates that a
    train is still present.

The timeout and safe-state behaviour must be implemented and tested in
the actual ECU software.

------------------------------------------------------------------------

## 6. Hardware Requirements

  ----------------------------------------------------------------------------
                   No. Component                     Quantity Purpose
  -------------------- ----------------- -------------------- ----------------
                     1 LPC2129 ARM7                         2 ECU1 and ECU2
                       microcontroller                        
                       board                                  

                     2 TJA1050 CAN                          2 CAN
                       transceiver                            physical-layer
                                                              interface

                     3 IR obstacle                          2 Train entry and
                       sensor module                          exit detection

                     4 16×2 LCD                             1 Status dashboard

                     5 SG90 / MG90S                         1 Gate movement
                       servo motor with                       
                       gate arm                               

                     6 Red and green                    1 set Crossing signal
                       LEDs                                   indication

                     7 Buzzer                               1 Audible warning

                     8 Model railway                    1 set Prototype
                       track and toy                          demonstration
                       train                                  

                     9 Suitable power             As required Power and
                       supply, jumper                         circuit
                       wires and 120 Ω                        connections
                       resistors                              
  ----------------------------------------------------------------------------

**Not used:** HC-SR04 ultrasonic sensor. Train detection is performed
only by IR1 and IR2.

------------------------------------------------------------------------

## 7. Software and Development Tools

-   **Keil µVision** -- Embedded C development and compilation for
    LPC2129.
-   **Flash Magic** -- Programming the LPC2129 microcontrollers.
-   **Embedded C** -- Firmware development.
-   **CAN analyser / serial debugging tools** -- Monitoring and
    debugging communication.
-   **Proteus** -- Optional circuit simulation, where supported by the
    required components.

------------------------------------------------------------------------

## 8. Testing Checklist

  -----------------------------------------------------------------------
  Test                    Procedure               Expected result
  ----------------------- ----------------------- -----------------------
  IR1 entry detection     Pass the train in front Train count increments
                          of IR1                  

  IR2 exit detection      Pass the train in front Train count decrements
                          of IR2                  when valid

  CAN transmission        Monitor ECU1 CAN        `TRAIN_STATUS` frames
                          messages                are transmitted

  CAN reception           Send train-state        ECU2 responds to the
                          updates from ECU1       received state

  Gate closing            Trigger the entry       Warning is activated
                          sequence                and servo closes the
                                                  gate

  Gate reopening          Trigger the exit        Gate opens after the
                          sequence until count is clearance condition
                          zero                    

  Multiple-train sequence Trigger entry more than Gate remains closed
                          once before             until the count returns
                          corresponding exits     to zero

  CAN failure             Interrupt CAN           ECU2 enters the
                          communication           configured safe state

  LCD dashboard           Run a complete train    Displayed status
                          cycle                   follows the system
                                                  state
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 9. Safety Notes and Limitations

-   This is an educational model-scale prototype, not a certified
    railway signalling or safety system.
-   IR sensors detect objects at a limited range and can be affected by
    sunlight, dirt, alignment and the reflective properties of the
    train.
-   The prototype assumes a defined track layout and a known train
    direction.
-   The servo motor operates a lightweight model gate; it is not
    suitable for a full-size railway barrier.
-   A real railway installation would require certified detection,
    redundant safety mechanisms, professional signalling design and
    regulatory approval.
-   The CAN fail-safe response must be validated through fault-injection
    tests before relying on it in a demonstration.

------------------------------------------------------------------------

## 10. Future Enhancements

-   Add a second crossing-control unit for warning signals on both road
    sides.
-   Add station-to-crossing communication for earlier warnings.
-   Add GSM or IoT notifications to a control room.
-   Add camera-based monitoring for vehicles trapped on the crossing.
-   Add battery backup and solar power.
-   Expand the network with additional CAN nodes.

------------------------------------------------------------------------

## 11. Project Summary

RailSafe CAN demonstrates a dual-ECU railway level-crossing automation
system using LPC2129 microcontrollers and CAN communication. ECU1 uses
two IR sensors to detect train entry and exit, maintain the train count
and display system information. ECU2 controls the servo-operated gate,
signal LEDs and buzzer based on the train status received over CAN. The
gate reopens only after the exit detection logic confirms that the
crossing is clear.

**Train detection method: IR sensors only (IR1 -- entry, IR2 -- exit).
No ultrasonic sensor is used.**
        0 Open
        1 Closing
        2 Closed
        3 Opening

The alive counter can be incremented with each periodic status message
so that the receiving ECU can monitor message updates.

------------------------------------------------------------------------

## 5. Fail-Safe Behaviour

The intended fail-safe behaviour is:

-   ECU2 monitors the arrival of valid `TRAIN_STATUS` messages.
-   If no valid train-status message is received within the configured
    timeout (the design document specifies 500 ms), ECU2 enters the safe
    state.
-   The safe state is: gate closed, red warning LED on and buzzer on.
-   The gate must not reopen while the train count indicates that a
    train is still present.

The timeout and safe-state behaviour must be implemented and tested in
the actual ECU software.

------------------------------------------------------------------------

## 6. Hardware Requirements

  ----------------------------------------------------------------------------
                   No. Component                     Quantity Purpose
  -------------------- ----------------- -------------------- ----------------
                     1 LPC2129 ARM7                         2 ECU1 and ECU2
                       microcontroller                        
                       board                                  

                     2 TJA1050 CAN                          2 CAN
                       transceiver                            physical-layer
                                                              interface

                     3 IR obstacle                          2 Train entry and
                       sensor module                          exit detection

                     4 16×2 LCD                             1 Status dashboard

                     5 SG90 / MG90S                         1 Gate movement
                       servo motor with                       
                       gate arm                               

                     6 Red and green                    1 set Crossing signal
                       LEDs                                   indication

                     7 Buzzer                               1 Audible warning

                     8 Model railway                    1 set Prototype
                       track and toy                          demonstration
                       train                                  

                     9 Suitable power             As required Power and
                       supply, jumper                         circuit
                       wires and 120 Ω                        connections
                       resistors                              
  ----------------------------------------------------------------------------

**Not used:** HC-SR04 ultrasonic sensor. Train detection is performed
only by IR1 and IR2.

------------------------------------------------------------------------

## 7. Software and Development Tools

-   **Keil µVision** -- Embedded C development and compilation for
    LPC2129.
-   **Flash Magic** -- Programming the LPC2129 microcontrollers.
-   **Embedded C** -- Firmware development.
-   **CAN analyser / serial debugging tools** -- Monitoring and
    debugging communication.
-   **Proteus** -- Optional circuit simulation, where supported by the
    required components.

------------------------------------------------------------------------

## 8. Testing Checklist

  -----------------------------------------------------------------------
  Test                    Procedure               Expected result
  ----------------------- ----------------------- -----------------------
  IR1 entry detection     Pass the train in front Train count increments
                          of IR1                  

  IR2 exit detection      Pass the train in front Train count decrements
                          of IR2                  when valid

  CAN transmission        Monitor ECU1 CAN        `TRAIN_STATUS` frames
                          messages                are transmitted

  CAN reception           Send train-state        ECU2 responds to the
                          updates from ECU1       received state

  Gate closing            Trigger the entry       Warning is activated
                          sequence                and servo closes the
                                                  gate

  Gate reopening          Trigger the exit        Gate opens after the
                          sequence until count is clearance condition
                          zero                    

  Multiple-train sequence Trigger entry more than Gate remains closed
                          once before             until the count returns
                          corresponding exits     to zero

  CAN failure             Interrupt CAN           ECU2 enters the
                          communication           configured safe state

  LCD dashboard           Run a complete train    Displayed status
                          cycle                   follows the system
                                                  state
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 9. Safety Notes and Limitations

-   This is an educational model-scale prototype, not a certified
    railway signalling or safety system.
-   IR sensors detect objects at a limited range and can be affected by
    sunlight, dirt, alignment and the reflective properties of the
    train.
-   The prototype assumes a defined track layout and a known train
    direction.
-   The servo motor operates a lightweight model gate; it is not
    suitable for a full-size railway barrier.
-   A real railway installation would require certified detection,
    redundant safety mechanisms, professional signalling design and
    regulatory approval.
-   The CAN fail-safe response must be validated through fault-injection
    tests before relying on it in a demonstration.

------------------------------------------------------------------------

## 10. Future Enhancements

-   Add a second crossing-control unit for warning signals on both road
    sides.
-   Add station-to-crossing communication for earlier warnings.
-   Add GSM or IoT notifications to a control room.
-   Add camera-based monitoring for vehicles trapped on the crossing.
-   Add battery backup and solar power.
-   Expand the network with additional CAN nodes.

------------------------------------------------------------------------

## 11. Project Summary

RailSafe CAN demonstrates a dual-ECU railway level-crossing automation
system using LPC2129 microcontrollers and CAN communication. ECU1 uses
two IR sensors to detect train entry and exit, maintain the train count
and display system information. ECU2 controls the servo-operated gate,
signal LEDs and buzzer based on the train status received over CAN. The
gate reopens only after the exit detection logic confirms that the
crossing is clear.

**Train detection method: IR sensors only (IR1 -- entry, IR2 -- exit).
No ultrasonic sensor is used.**
