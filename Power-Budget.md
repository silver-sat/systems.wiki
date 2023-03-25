[Old Power Budget Spreadsheet](https://docs.google.com/spreadsheets/d/1MCghrD-N5sAPgfTAAcaw2E6W3BX2ZuSmn4Ke7IUGwqk/edit?usp=sharing) <br>
[New Power Budget Spreadsheet](https://docs.google.com/spreadsheets/d/1MC_1ltNatzTzL2cMoPYZurw5iloWj9_D/edit?usp=sharing&ouid=110109580254606038983&rtpof=true&sd=true)

The referenced spreadsheet can be used to run scenarios based on various operating models.
The summary of our current estimate is on the Summary Tab.

Estimates are provided for a typical case and for a max estimate.  Max estimate margin factors are also tablulated in the spreadsheet.
Estimates will be revised as measured data becomes available.

## Energy Sources and Sinks
![Energy Sources   Sinks](https://user-images.githubusercontent.com/64690557/227735727-d7d13cf1-fe13-41d6-b908-8787d0a0f036.jpg)

## Orbit Estimates

|  | Time (minutes) | Time(hours) | Time(seconds) |
| -- | -- | -- | -- |
| total | 92 | 1.53 | 5520 |
| light | 56 | 0.93 | 3360 |
| dark | 36 | 0.60 | 2160 |

## Power Scenarios
<html><body>

Scenarios |   |   |  
-- | -- | -- | --
  | "SLEEP" | "PHOTO" | "COMMS"
  | Beacons Only | Photo w/Beacons | Tweet w/ Beacons
  |   |   |  
Number of beacons | 61 | 61 | 56
  |   |   |  
  |   |   |  
Input Energy | 6746 | 6746 | 6746
  |   |   |  
Input Diode | 464 | 464 | 464
MPP Charger | 628 | 628 | 628
Net input to battery | 5654 | 5654 | 5654
  |   |   |  
Heaters | 153 | 153 | 153
EPS | 153 | 153 | 408
Payload |   | 567 | 463
Radio (receive) | 1199 | 1199 | 1199
Radio (beacons) | 614 | 614 | 564
Radio (tweet) | 0 | 0 | 901
Avionics | 1265 | 1265 | 911
Net out of battery | 3385 | 3952 | 4599
  |   |   |  
Net Excess Energy | 2269 | 1702 | 1054
  |   |   |  
Net Converter Losses | 465 | 567 | 707
Payload | 0 | 102 | 83
Radio (beacons) | 111 | 111 | 102
Radio (tweet) | 0 | 0 | 168
Avionics | 354 | 354 | 354

<!--EndFragment-->
</body>
</html>

## Assumptions

<html><body>
<!--StartFragment--><google-sheets-html-origin>

Constants (used elsewhere) & Assumptions |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | --
Morse unit time | 67 | milliseconds |   |   |   |  
Tweet Time | 5 | minutes | "worst case"?, limited by max pass time |   |   |  
Tweet Time | 400 | seconds |   |   |   |  
Tweet transmit fraction | 80% | the radio will be in transmit X% of the time. |   |   |   | NOTE: this is not the link utilization.  The radio could be in transmit (like when there's an error) longer than it's receiving.  This is because TCP will try to open up the window to push more data, but won't know until it gets a NACK.
Beacon interval | 90 | seconds |   |   |   |  
MEV margins | 5% | from datasheet typical (no max spec'd) |   |   |   |  
MEV margins | 20% | on engineering estimates |   |   |   |  
EPS supply efficiency |   |   |   |   |   | Each module separately includes energy due to supply efficiency (because of different operating modes)
5V bus | 82% | min | @2A | from EPS datasheet |   | LUP5V is assumed to be 100% efficient off of 5V bus (so net is value in B10)
5V loss factor | 22% |   | multiply by Pout to get loss |   |   |  
3.3V bus | 72% | min | @2A | from EPS datasheet |   |  
3.3V loss factor | 39% |   |   |   |   |  
  |   |   |   |   |   |  
  |   |   |   |   |   |  
Other Assumptions |   |   |   |   |   |  
1. We will not attempt a tweet unless a pass is greater than 300 seconds (5 minutes).  See contact time with ground station graph on systems wiki. |   |   |   |   |   |  
2. Avionics will shut down an active tweet if it takes longer than X seconds. |   |   |   |   |   |  
3. Input power is contributed only from one side.  We really need an STK simulation to get a better estimate. |   |   |   |   |   |  
4. Antenna can be switched off after it is deployed.  (run off LUP5V? Would need to move Payload to 5V) |   |   |   |   |   |  
5. No energy captured from Albedo or other IR radiation sources (Earth) |   |   |   |   |   |  

<!--EndFragment-->
</body>
</html>
