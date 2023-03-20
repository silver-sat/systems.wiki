The satellite's radio is based on the AX5043.  We operate in two modes: an ASK mode to create the CW beacon and a GMSK mode as our main data link.

For testing and initial development, our base station is simply a second copy of the radio board.  This will be modified to incorporate a power amplifier in the final configuration.

Multiple factors impact our link:
1. The file size of the photo defines the amount of data we need to transfer.  Estimates are based on a max file size of 75 kB.
2. Simulations were performed using STK to determine the time necessary to transfer the file.
3. There is no link-layer protocol.  TCP/IP is used to serve this function for the transfer of data to the social media site.
4. The ground station provides a proxy to convert from http to https on the ground.  This ensures that the data is unencrypted so that anyone can receive the data.

Error handling may be enhanced by incorporating forward error correction (FEC), particularly for burst-type errors.

## Required error performance
At 9600 baud, it takes a minimum of 62.5 seconds to complete a transfer one-way.  Assuming that our link utilization is about 25%, the estimated transfer time is about 250 seconds, which is just within our estimated contact time (see below), but doesn't leave a lot of room for setup and establishing the link.  

## Doppler compensation
The AX5043 synthesizer can be retuned without requiring a recal of the synthesizer provided the step size is below X MHz.  This is well within our expected doppler shift (+/- 10 kHz).

Packet size has not yet been optimized, but the radio is limited to a maximum of 512 byte packets.  

Another limitation of the AX5043 is that the switch from Transmit to Receive (and vice-versa) must be performed manually (i.e. not automatically by the radio).  In practice, this requires a method to perform clear channel assessment (CCA).  Since this is a point-to-point link, simply checking the current channel RSSI has been tested and working for AWGN links.  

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

## Contact time estimates from STK simulation
![Contact_Time](https://user-images.githubusercontent.com/64690557/226425949-37698390-8a7c-4d5c-8a2d-68c0e1ae7c88.jpg)
