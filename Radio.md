## Radio System Block Diagram
![Satellite_Radio](https://user-images.githubusercontent.com/64690557/226666798-f83cfb82-de25-46a8-9189-c026025434f0.jpg)

The satellite's radio is based on the AX5043.  We operate in two modes: an ASK mode to create the CW beacon and a GMSK mode as our main data link.

For testing and initial development, we've used a mock base station, simply a second copy of the radio board.  This will ultimately be modified to something closer to the architecture on the Ground Station page.

Multiple factors impact our link:
1. The file size of the photo defines the amount of data we need to transfer.  Estimates are based on a max file size of 75 kB.
1. Simulations were performed using STK to determine the time necessary to transfer the file.
1. There is no link-layer protocol.  TCP/IP is used to serve this function for the transfer of data to the social media site.  TCP assumes that lost packets are due to congestion, so the rate at which packets are lost/dropped will affect the packet transfer rate.
1. We are secondary on the channel, so it is entirely possible we may get significant interference and lose packets during a transfer.
1. The packet error rate (PER) needs to be below some threshold, which is TBD.  Packet error rate is far easier to test than bit error rate, because the system is natively set up to transfer packets.

The ground station provides a proxy to convert from http to https on the ground.  This ensures that the data is unencrypted so that anyone can receive the data.

## Estimating the AX5043 receiver performance
The AX5043 was designed for terrestrial short-range links.  Referring to the datasheet, the input sensitivity is not specified at 433 MHz, but the data in Table 11 of the AX5043 datasheet is the same for both 433 and 868, so the value for IS<sub>BER868</sub> can be used.  Furthermore, Table 11 does not include h=0.5, but the spec in Table 12 does. Datasheet sensitivity includes the matching network.

Per the datasheet, the sensitivity for FSK, BER=10<sup>-3</sup> without FEC, h=0.5, 10 kbps is -116 dBm.  With FEC, it is -122 kbps (5 kbps after correction).
For a terrestrial link (T=290K), No = -174 dBm/Hz.  
Assume the bandwidth is set for 14.4 kHz (without FEC, using (1+h)*baud rate).  
And FSK @ 10<sup>-3</sup> BER (coherent) requires about 10 dB Eb/No.  

Summing it all up, the AX5043 loss from theoretical is approximately 6.4 dB.  
We assume this is the sum of noise figure and implementation losses (phase noise and other impairments), but the net effect is still the same.  
We can recover some of that (~ 2dB?) by adding an LNA into the receive chain.

## Beacon Format
The beacon data includes the Call Sign for the satellite, a space, and four alpha characters representing the status of each satellite subsystem board.  The beacon string is then converted to Morse code, and transmitted as OOK (on-off keying, essentially a CW morse code sequence) on our primary data frequency.

## Frame Format
Without FEC, the radio sends a preamble consisting of N bytes of an alternating 1/0 pattern (0x7E when using FEC) to synchronize the receiver clock.  
Frames use HDLC format.  HDLC is a requirement for FEC.  

Data is NRZI (non-return to zero, inverted) encoded.  

Operation is similar to AX.25 using UI frames.  Normally the linux kernel would construct the remainder of the frame, however we are using <b>tncattach</b> in order to reduce the per packet overhead.  <b>tncattach</b> only adds 4 bytes of overhead compared to 16 for kissattach/AX.25.

The AX5043 automatically adds the start and end flags (0x7E) and handles bit-stuffing.  A 16-bit CRC frame check sequence is also added.  The address and control fields are not used.


## Required error performance
At 9600 baud, it takes a minimum of 62.5 seconds to complete a transfer one-way.  Assuming that our link utilization is about 25%, the estimated transfer time is about 250 seconds, which is just within our estimated contact time (see below), but doesn't leave a lot of room for setup and establishing the link.  

Packet size has not yet been optimized, but the radio is limited to a maximum of 512 byte packets.  

Error handling may be enhanced by incorporating forward error correction (FEC), particularly for burst-type errors, but has not yet been tested.

## Doppler compensation
The radio AFC has a practical limit of +/- ¼ of the filter bandwidth.  The filter bandwidth is typically set to (1+h)*baud_rate, so for 9600 baud GMSK, the AFC range is +/- 3600 Hz.  At 19200, the range becomes +/- 7200 Hz.  Typical max doppler is about +/- 10 kHz.  Therefore, we will likely need to re-tune the synthesizer during a transfer.  Fortunately, the AX5043 is designed to support frequency hopping.

Per the AX5043 datasheet, switches between FREQA and FREQB are done in 30uS typical (“frequency hop”).  Re-ranging of the VCO is only required if the frequency change is greater than 2.5 MHz.  The TX frequency should be stored in FREQA and RX in FREQB.  Therefore we will likely need to modify the frequency change commands to include both frequencies (or just the amount of doppler compensation and allow the frequencies to be calculated)  

Note that since the direction of the shift is different from uplink to downlink, we will also be shifting depending on the transmit/receive state of the radio.  From the perspective of the ground, the transmitter gets offset downward and the receiver gets offset upward, when the satellite is approaching (and vice versa when it is receding).  The radio will need to switch between the two frequencies when it switches from Tx to Rx (only on the ground, the satellite does nothing).

## AX5043 limitations
As per the device errata, the AX5043 must be manually changed from Transmit to Receive (i.e. not automatically by the radio).  In practice, this requires a clear channel assessment (CCA) algorithm to determine when it is safe to switch.  Since this is a point-to-point link, simply checking the current channel RSSI has been tested and working for AWGN links.  

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-bde5a17a-7fff-e1c9-b6ab-cf74aa831c0d">

## Primary Radio Communication Parameters

Parameter | Value | Notes
-- | -- | --
Modulation (data mode) | GFSK (BT=0.5) | Default.  Also supports FSK. 
Data encoding | NRZI (inverted, differential) when using HDLC NRZ when using IL2P | Scrambling has not been enabled for HDLC IL2P scrambles the header and the payload
Deviation | +/- 3.168 kHz (h=0.66) | Deviation = ½* h * bitrate
Transmit BW | 16.023 KHz (9600 baud) | Transmit BW = (1+h)*BITRATE 
Symbol rate (BITRATE) without FEC | 9600 bps |  
Error Correction | IL2P Payload uses Reed Solomon (255,239) IL2P Header uses Reed Solomon (255, 253) Primitive Element is 1 (not in IL2P spec!) | Library handles zero padding, so transmitted packet can be less than 255
Operating frequency range | 400 to 520 MHz | Configurable
Operating frequency | TBD | 433 MHz used for testing, satellite amateur band is between 435 to 438 MHz
Receiver Bandwidth | 16.023 kHz |  
Error control | 16-bit CCITT CRC per packet.  Hamming encoded when IL2P is enabled.  Hardware CRC checking is disabled when using IL2P. | See AX5043 programming manual for the polynomial for hardware CRC (CCITT).  CRC bytes are always sent (even in RS mode).  Packets with CRC errors are not dropped when in RS mode by the hardware.
Radio Serial1 settings | 9600, N, 8, 1 | 
Radio Serial0 settings | 19200, N, 8, 1 | 

</div><!--EndFragment-->
</body>
</html>

## Contact time estimates from STK simulation
![Contact_Time](https://user-images.githubusercontent.com/64690557/226425949-37698390-8a7c-4d5c-8a2d-68c0e1ae7c88.jpg)
