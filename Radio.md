<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-bde5a17a-7fff-e1c9-b6ab-cf74aa831c0d">

## Primary Radio Communication Parameters

Parameter | Value | Notes
-- | -- | --
Modulation (data mode) | GMSK (h=0.5) |  
Data encoding | NRZI | Add Interleaving/Scrambling?
Deviation | +/- 2.4 kHz (h=0.5) | Deviation = ½* h * bitrate, 3.2 kHz (h= 0.67), used for testing so far
Transmit BW | 28.8 KHz (main lobe) (19.2kbaud),14.4 KHz (9600 baud) | Transmit BW = (1+h)*BITRATE,(note that the AX library is using a strange ⅚ factor (i.e. (5/6 + h)* bitrate) for the Rx BW)
Symbol rate (BITRATE) with FEC | 19.2kbps |  
Symbol rate (BITRATE) without FEC | 9600 bps |  
FEC | Rate 1/2 , k=7 | Verify constraint length
Operating frequency range | 400 to 520 MHz | Configurable
Operating frequency | TBD | 433 MHz used for testing, satellite amateur band is between 435 to 438 MHz
Receiver Bandwidth | TBD |  
Error control | 16-bit CRC per packet. | See AX5043 programming manual for the polynomial
Radio Serial1 settings | 19200, N, 8, 1 | Used for testing
Radio Serial0 settings | 57600, N, 8, 1 | Used for testing

</div><!--EndFragment-->
</body>
</html>