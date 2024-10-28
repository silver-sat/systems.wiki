The main subsystems for the Silversat cubesat are shown in the diagram.  

Five out of six of the solar panels are purchased from Endurosat.  Four are X/Y panels and the Z+ panel is integrated with the Antenna.  The sixth, Z- panel is an aluminum plate.

![Cubesat Architecture](https://user-images.githubusercontent.com/64690557/226221052-6e4b74dc-e593-4601-813b-0f34247ac9ae.jpg)

The satellite shares a common PC104-like backplane design.  Each subsystem's power rails are protected against single event effects by an eFuse.

## Functional Description of each Major Subsystem
### Avionics
The Avionics board for our Cubesat provides the main controls over all of the other subsystems onboard the cubesat. It does this via the main microcontroller, the ATSAMD21G18A, which then controls some onboard sensors, the real-time clock DS1337S+, the IMU MPU6050, and the FRAM CY15B256J. The DS1337S+ which communicates over the “critical” I2C controls the primary “photo” mode of the satellite by allowing us to control at what point in the orbit we are going to take an image using time. The MPU 6050 along with the CY15B256J use the non-critical I2C lines which are switched with the SN74CB3Q3306 I2C switch. The MPU 6050 detects translational and rotational acceleration, which allows us to identify whether the satellite is tumbling. The CY15B256J FRAM acts as a storage medium for our microcontroller to store data that will persist past power shutoff. The Avionics board communicates with the other subsystem boards via RS422/485 serial communication using the SN65HVD70D transceiver and the 74LVC1G07 Open-Drain Buffer for triple voted direct communication with the payload board. The board is equipped with the TPS3813 watchdog which protects the microcontroller from entering a boot loop or other similar failure mode. The board also contains the FPF2000 e-fuse to protect the ICs from drawing too much current.

### EPS
The Electrical Power system (EPS) is a module purchased from EnduroSat (the EnduroSat EPS 1).  The module contains 2 Lithium-Polymer batteries for a total capacity of 10W-h.  The EPS provides +5V, +3.3V and raw battery voltage to the other boards in the CubeSat.
### Payload 
The Payload subsystem is responsible for taking pictures and
sending those pictures to the ground, either as an SSDV stream or as a tweet to X (formerly twitter). The board itself has two main features, a raspberry pi and a UCamIII camera. The Raspberry Pi is the brains of the board and is responsible for telling the camera to take pictures, storing the pictures, and generating the data stream for the downlink and sending it to the radio.  In 'tweet-from-space' mode, the Raspberry Pi also implements the TCP/IP stack. The camera is mounted to the bottom of the board and pokes through a hole in avionics. The Payload board also has the ability to pull up new code from GitHub in the case of a failure. To receive commands the payload board has triple voted lines connected to avionics so it knows when to turn on, take a picture or send a tweet, and when to turn off.
### Radio
The satellite's radio is based on the AX5043, with an external power amplifier and microcontroller. We operate in two modes: an ASK mode to create the CW beacon and a GFSK (h=0.5) mode as our main data link. The link is half-duplex, and operates at 9600 bps.  The on-board microcontroller implements the Improved Layer 2 Protocol (IL2P). 

