[Old Power Budget Spreadsheet](https://docs.google.com/spreadsheets/d/1MCghrD-N5sAPgfTAAcaw2E6W3BX2ZuSmn4Ke7IUGwqk/edit?usp=sharing) <br>
[New Power Budget Spreadsheet](https://docs.google.com/spreadsheets/d/1dp6CArIsZ7EpnGifNeov6AA3ORsnarb2/edit?usp=sharing&ouid=104810863352029301257&rtpof=true&sd=true)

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

<google-sheets-html-origin style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">

  | "SLEEP" | "PHOTO" | "COMMS" | "SSDV"
-- | -- | -- | -- | --
  | Beacons Only | Photo w/Beacons | Command/ Telemetry or tweet | SSDV downloads w/ Beacons
  |   |   |   |  
Number of beacons (per orbit) | 61 | 61 | 57 | 40
  |   |   |   |  
Input Energy | 10119 | 10119 | 10119 | 10119
  |   |   |   |  
Input Diode | 464 | 464 | 464 | 464
MPP Charger | 965 | 965 | 965 | 965
Net input to battery | 8689 | 8689 | 8689 | 8689
  |   |   |   |  
Heaters | 127 | 127 | 127 | 127
EPS | 408 | 408 | 408 | 408
Payload | 0 | 342 | 855 | 2493
Radio (receive) | 1156 | 1156 | 1156 | 1156
Radio (beacons) | 1392 | 1392 | 1301 | 913
Radio (payload ops) | 0 | 0 | 883 | 2650
Avionics | 464 | 464 | 464 | 464
Net out of battery | 3547 | 3889 | 5194 | 8210
watts(OAP) | 0.643 | 0.704 | 0.941 | 1.487
Net Excess Energy | 5143 | 4800 | 3495 | 479
  |   |   |   |  
Net Converter Losses | 628 | 757 | 1251 | 2391
Payload | 0 | 129 | 322 | 937
Radio (beacons) | 529 | 529 | 494 | 347
Radio (Payload ops) | 0 | 0 | 336 | 1007
Avionics | 99 | 99 | 99 | 99


</google-sheets-html-origin>

## New Constants and Assumptions
<google-sheets-html-origin style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">

SSDV transmission on time | 2 | minutes
-- | -- | --
SSDV transmission on time | 120 | seconds
SSDV sessions per orbit | 6 |  
Total SSDV on time | 720 | seconds
Tweet Time | 5 | minutes worst case
Tweet Time | 300 | seconds
Tweet transmit fraction | 80% | the radio will be in transmit X% of the time.
Morse unit time | 100 | milliseconds
Beacon interval | 90 | seconds
Beacon interval (SSDV) | 120 | seconds
MEV margins | 5% | from datasheet typical (no max spec'd)
MEV margins | 20% | on engineering estimates
EPS supply efficiency |   |  
5V bus | 62% | min
5V loss factor | 60% |  
3.3V bus | 43% | min
3.3V loss factor | 133%

</google-sheets-html-origin>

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

Other Assumptions  
1. We will not attempt a tweet unless a pass is greater than 300 seconds (5 minutes).  See contact time with ground station graph on systems wiki.
2. Avionics will shut down an active tweet if it takes longer than 10 minutes.
3. Input power is contributed only from one side. 
4. Antenna can be switched off after it is deployed.  
5. No energy captured from Albedo or other IR radiation sources (Earth)
6. SSDV mode will be scheduled in sessions. In each session, the payload is powered on, and then the picture is transmitted 4 times.
7. SSDV picture size is 320x240
8. Beacon period increased to 2 minutes during orbits with SSDV session

<!--EndFragment-->
</body>
</html>
