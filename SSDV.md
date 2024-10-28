Silversat has implemented a Slow Scan Digital Video mode derived from the system described here: [UKHAS wiki](https://ukhas.org.uk/doku.php?id=guides:ssdv)
Payload size was adjusted to the maximum allowed by the Silversat Radio using the IL2P protocol.
Since the IL2P protocol provides RS(255,239) encoding, the FEC bytes were not included in the SSDV packets.  The sync byte was limited to 1, because IL2P provides frame synchronization.

# Proof of Concept System and Results
We assembled a proof of concept system using the configuration shown below:
![Screenshot 2024-10-28 141030](https://github.com/user-attachments/assets/da757950-5a68-4cb6-914d-748b075d44be)
The left side represents the Silversat Satellite.  It consists of a Raspberry Pi (standing in for our Payload board) and a Silversat Radio board. 
The right side represents a configuration that an amateur radio operator could reasonably put together.  In our setup we used an Analog Devices Pluto SDR (ADALM-PLUTO), but this could be replaced with a much lower cost RTL-SDR.  
We assumed that doppler compensation would be added later via a third party software tie-in, such as gpredict.

The proof-of-concept demonstration proceeds as follows:
1. A suitable image is selected.
2. The SSDV image packets are generated on the Satellite's RPi.  The selected image is encoded using the ssdv image processing software available here: [ssdv](https://github.com/fsphil/ssdv).  We used the Silversat Radio Club's group callsign (KC3VVW), and 0 for the ID.  Packet sizes were limited to 195 bytes.  We also encoded with no FEC, and left the jpeg quality level at the default (4).
3. Using a small Python script was created ([ssdv_test](https://github.com/silver-sat/Radio_Software/blob/main/gnuradio/ssdv_test.py)) which pushes the packets created in step 2 through the payload serial port.
4. Using the provided gnu radio companion flow 
