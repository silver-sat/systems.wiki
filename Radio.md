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
Some definitions are needed to understand the Silversat framing convention.

A _Radio Packet_ uses either HDLC or ‘Raw, Pattern Match’ framing.  The radio automatically includes a CRC (type specified by the mode) on each packet and checks it upon reception when using HDLC. 
When using Raw, Pattern Match framing, the generation of the hardware CRC bytes is disabled.  These packets start with a Preamble (N, 0xAA bytes), followed by a frame sync (0x33, 0x55, 0x33, 0x55), followed by the packet length byte.  This ‘AX5043’ frame encapsulates an IL2P frame.

_Data Packets_ are kiss-encoded frames coming from either the proxy computer or from the Payload board.

_Command Packets_ are either a Local command (i.e. to a local endpoint), identified by the KISS command byte, or a Remote command, destined for the command processor at the other end of the link.  Remote commands are treated like Data packets by the radio except that upon reception, the destination address is used to identify routing to the appropriate endpoint.

_KISS Packets_ are formatted packet containing either a Data Packet or Command packet.  KISS is used to delimit packets in the Radio processor memory.

_Local/Remote_ - Local refers to the endpoint connected to the radio.  Remote refers to an endpoint connected via the radio.

_Endpoint_ - refers to either Payload or Avionics, or the Ground Station computer or Proxy.  The endpoint does not necessarily refer to hardware (e.g. the Ground station and Proxy could be hosted on the same hardware)

_IL2P - Improved Layer 2 Protocol_ - “IL2P is a Layer 2 packet format that incorporates Forward Error Correction (FEC), packet-synchronous scrambling, and efficient encoding of variable-length packets for narrow-band digital data links.”  Silversat uses IL2P, tunneled through AX5043 framing.  The AX5043 framing allows us to use the packet logic.
A typical IL2P enabled frame will look like:

`AX5043 Preamble + AX5043 Frame Sync + Length byte + KISS Command Byte + IL2P Frame Sync + IL2P Header + IL2P Header Parity + IL2P Payload + IL2P Payload Parity + IL2P CRC (Hamming encoded)`

IL2P uses NRZ encoding, with no HDLC bit-stuffing.  In the AX5043 this requires “Raw, Pattern Match” framing.  The AX5043 automatic CRC checking is disabled.  

**Note** that the error correcting capability of the Reed Solomon codec will allow you to exceed the maximum packet size (by 8) due to scrambling (the errors get spread over an equivalent number of symbols) at the expense of actually correcting real bit errors.  Don’t do that.

## Required error performance
At 9600 baud, it takes a minimum of 62.5 seconds to complete a transfer one-way.  Assuming that our link utilization is about 25%, the estimated transfer time is about 250 seconds, which is just within our estimated contact time (see below), but doesn't leave a lot of room for setup and establishing the link.  

Packet size has not yet been optimized, but the radio is limited to a maximum of 512 byte packets.  However, we are currently limited to 239 byte packets (AX5043 max chunk size -1)

## Doppler compensation
The radio AFC has a practical limit of +/- ¼ of the filter bandwidth.  The filter bandwidth is typically set to (1+h)*baud_rate, so for 9600 baud GMSK, the AFC range is +/- 3600 Hz.  Typical max doppler is about +/- 10 kHz.  Therefore, we will likely need to re-tune the synthesizer during a transfer.  Fortunately, the AX5043 is designed to support frequency hopping.

Per the AX5043 datasheet, switches between FREQA and FREQB are done in 30uS typical (“frequency hop”).  Re-ranging of the VCO is only required if the frequency change is greater than 2.5 MHz.  The TX frequency should be stored in FREQA and RX in FREQB.  The Ground Station Software formats the doppler compensation values from GPredict and forwards them to the radio.  

The ground station radio switches between the two frequencies when it switches from Tx to Rx (only on the ground, the satellite does nothing).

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

## IL2P Implementation
Silversat is using IL2P in two different mission scenarios.  In both modes we are exclusively using UI packets.  In the SSDV mode there is no specific receiving station and the packet size is fixed (195 bytes), so we can use a fixed header format.  

In our Comms mode (talking to the ground station) we have implemented a point to point link.  However we do have variable sized packets.  So the IL2P header needs to be reconstructed on a packet by packet basis.  

In both modes we use our club callsign for the Source and Destination.  We are calling the satellite SSID 0 and the Ground Station SSID 1.  This allows us to create a 'base IL2P header' that is modified based on the size of the packet being sent.
  
![image](https://github.com/user-attachments/assets/91368384-120d-4487-b335-509a2db85463)

IL2P calculates the CRC using the originating AX.25 packet.  We construct an AX.25 header that is equivalent to our stored IL2P base header, and use that to calculate the packet CRC.  

Some details in the IL2P spec are missing.  The only things we had to go by to verify our understanding were the examples in both versions (v0.6 and v0.4) of the IL2P spec.  v0.4 was particularly helpful because it included the packet state at different points in the calculation.  This was especially important because we were developing for multiple platforms (Python on a Raspberry Pi with and without gnuradio, and C++ on our Arduino derivatives).

The generator (primitive element) for the IL2P RS codec is 1 (in the satellite code, derived from Direwolf) and 2 when using the reedsolo python library.  The CCITT CRC uses "0xFFFF" the as the initial and output, with REVIN and REVOUT True (X.25 style) (figuring this out was not easy).  We ended up having to use a different python package that allowed a custom configuration.  

It was also unclear what fields the CRC was calculated over, but ultimately figured out that it was meant to be over the 'originating' AX.25 package (which we don't really have, so we created a basic UI packet).  The "Reserved" bit is not discussed in the IL2P document (other than saying it's reserved), but based on testing with a NinoTNC, it needs to be set to "1" (and it won't work with 0!)

We first worked on sending packets to a NinoTNC using a direct hardwired connection between the AX5043 (on the DATA pin, and only when transmitting) to the NinoTNC input (suitably divided down (to about 200mV pk-pk), with the input amplifier set to 1 via the SIGNALS switches (at setting the mode to 9600 and 4800 baud).  Communication between our test radios is unaffected.  We also were able to verify that our extra 'AX5043' fields do not affect the IL2P layer.  

We then connected a YAESU FT-991 radio via the native data port.  The output was much lower and required the SIGNALS switch to be set enable the input amplifier.  We needed to adjust the FM Output level since TNC was indicating an overload (set to about 80)

We were able to send packets at both 4800 and 9600 baud from our AX5043 based radio to the Yaesu/NinoTNC.  Packet reception was verified using the TNC tools available here:[tnc tools](https://github.com/ninocarrillo/tnc-tools)    

## Contact time estimates from STK simulation
![Contact_Time](https://user-images.githubusercontent.com/64690557/226425949-37698390-8a7c-4d5c-8a2d-68c0e1ae7c88.jpg)
