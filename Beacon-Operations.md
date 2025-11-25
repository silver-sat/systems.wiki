The SilverSat beacon is a Morse code message sent at 16 wpm, at a commandable repeat time. Nominally, the beacon will transmit every 3 minutes.  The beacon will be commanded off when the ground station in Maryland is in contact with the satellite. The beacon is also turned off when the satellite is in SSDV mode.

The beacon consists of the satellite's call sign (WP2XGW) followed by four characters which give basic status of the four major subsystems: Power, Avionics, Payload and Radio. The key for these characters is below. The Payload character indicates the last action performed by the payload. The Radio character indicates the noise level the radio is currently measuring on the uplink, and whether the radio board has been reset.

**Beacon format: WP2XGW Power Avionics Payload Radio**

| Char | Power  | Char | Avionics  |Char | Payload | Char | Radio |
|---|---|---|---|---|---|---|---|
| S | Full Charge >4.1V | E | Everything OK | E | None | E | S-1 |
| E | Good >3.9V | S | Unknown Time | I | Comms Session, less than 1 minute | I | S-2 |
| I | Fair >3.7V | A | FRAM Init Error | V | Comms Session 1-2 minutes | S | S-3 |
| T | Poor < 3.7V | H | Antenna Deployment Error | W | Comms Session 2-3 minutes | T | S-4 |
| A | Unknown State | N | IMU Initialization Error | L | Comms Session 3-4 minutes | N | S-5 |
|  |   | U | Radio Connection Error | 5 | Comms Session 4-5 minutes | A | S-6 |
|  |   | I | Spacecraft Tumbling | A | Comms Session 5-6 minutes | H | S-7 |
|  |   | D | RTC Initialization Error | H | Comms Session 6-7 minutes | D | S-8 |
|  |   | R | Power Initialization Error | M | Comms Session 7-8 minutes | R | S-9 and above |
|  |   | T | Watchdog Reset | 4 | Comms Session 8-9 minutes | U | S-1 + Reset |
|  |   | 5 | Unknown State | 6 | Comms Session 9-10 minutes | 5 | S-2 + Reset |
|  |   |   |   | C | Communicate_Timeout | B | S-3 + Reset |
|  |   |   |   | B | Photo Session, less than 1 minute | V | S-4 + Reset |
|  |   |   |   | S | Photo Session 1-2 minutes | F | S-5 + Reset |
|  |   |   |   | T | Photo Session 2-3 minutes | L | S-6 + Reset |
|  |   |   |   | N | Photo Session 3-4 minutes | M | S-7 + Reset |
|  |   |   |   | R | Photo Session 4-5 minutes | 4 | S-8 + Reset |
|  |   |   |   | U | Photo Session 5-6 minutes | G | S-9 + Reset |
|  |   |   |   | D | Photo Session 6-7 minutes |   |   |
|  |   |   |   | F | Photo Session 7-8 minutes |   |   |
|  |   |   |   | G | Photo Session 8-9 minutes |   |   |
|  |   |   |   | K | Photo Session 9-10 minutes |   |  |
|  |   |   |   | O | Photo_Timeout |   |  |
|  |   |   |   | 7 | Overcurrent Fault <1 minute |   |  |
|  |   |   |   | X | Overcurrent Fault 1-2 minutes |   |  |
|  |   |   |   | Z | Overcurrent Fault 2-3 minutes |   |  |
|  |   |   |   | P | Overcurrent Fault 3-4 minutes |   |  |
|  |   |   |   | 3 | Overcurrent Fault 4-6 minutes |   |  |
|  |   |   |   | J | Overcurrent Fault 6-8 minutes |   |  |
|  |   |   |   | Q | Overcurrent Fault 8-10 minutes |   |  |
|  |   |   |   | 9 | Unknown State |   |  |
|  |   |   |   | 0 | Undefined State |   |
