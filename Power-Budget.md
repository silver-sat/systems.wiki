[Power Budget Spreadsheet](https://docs.google.com/spreadsheets/d/1MCghrD-N5sAPgfTAAcaw2E6W3BX2ZuSmn4Ke7IUGwqk/edit?usp=sharing)

The referenced spreadsheet can be used to run scenarios based on various operating models.
The summary of our current estimate is on the Summary Tab.

Estimates are provided for a typical case and for a max estimate.  Max estimate margin factors are also tablulated in the spreadsheet.
Estimates will be revised as measured data becomes available.

<html><body>
<!--StartFragment--><google-sheets-html-origin>

Orbit period | 90 | minutes
-- | -- | --
Number of orbits | 16 |  

## Summarized power estimates based on 5 solar panels
<!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><google-sheets-html-origin>

  |   | Current Estimate |   |   |   | Max Estimate |   |  
-- | -- | -- | -- | -- | -- | -- | -- | --
  |   | per orbit | per day |   |   | per orbit | per day |  
Input energy |   | 5746 | 91936 | Joules |   | 4319 | 69104 | Joules
  |   |   |   |   |   |   |   |  
Orbit Type | Number | Energy each orbit |   |   |   | Energy each orbit |   |  
Photo w/ Beacons | 1 | 3792 | 3792 |   |   | 4244 | 4244 |  
Comms w/ Beacons | 2 | 5470 | 10940 |   |   | 6350 | 12700 |  
Beacon only | 13 | 3774 | 49062 |   |   | 4215 | 54795 |  
  |   |   | 63794 | Joules |   |   | 71739 | Joules
  |   |   |   |   |   |   |   |  
  |   | Margin | 28142 | Joules |   | Margin | -2635 | Joules
  |   |   | 30.61% |   |   |   | -3.81% |  
  |   |   |   |   |   |   |   |  
  | excess per orbit | 3120 |   |   | excess per orbit | 102 |   |  

<!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><google-sheets-html-origin>

### Assumptions for Current Estimate
* Input energy includes loss in charging circuitry
* Endurosat EPS
* System uses EPS 5V and 3.3V regulators
* LUP is lossless
* Only heaters 1 and 2 needed
* Heaters operate during of the dark interval
* Total charger efficiency is product of mppt converter efficiency and charger efficiency (i.e. no other losses)
* No energy captured from Albedo or other IR radiation sources (Earth)
* 1 year mission (16*365 = 5840 orbits, but not necesarilly "charging cycles")
* We can ignore what part of the charging cycle the battery happens to be in.  See note below.
* Payload current is averaged out to specified value in 1 minute (it's not, it draws 2x while booting).

### Assumptions for Max Estimate:
* Beacon takes 12 seconds
* Beacon interval increased to 3.5 minutes
* Solar cell efficiency degraded by 5%
* All heaters are used
* All heaters operate 40% of the dark period. (2X)
* Integrated blocking diodes are not heated and operate at -20C
* Input converter efficiency factors are each derated separately

<!--EndFragment-->
</body>
</html>