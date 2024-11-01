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
1. A suitable image is selected.  Our mentor likes Corgis...

![256px-Cardigan_Welsh_Corgi_Face](https://github.com/user-attachments/assets/a146d0bd-7342-4f9a-9b2e-4d39633ec979)

2. The SSDV image packets are generated on the Satellite's RPi.  The selected image is encoded using the ssdv image processing software available here: [ssdv](https://github.com/fsphil/ssdv).  We used the Silversat Radio Club's group callsign (KC3VVW), and 0 for the ID.  Packet sizes were limited to 195 bytes.  We also encoded with no FEC, and left the jpeg quality level at the default (4). Example command:

`./ssdv -e -c KC3VVW -i 0 -l 195 -n ../Downloads/256px-Cardigan_Welsh_Corgi_Face.jpeg output.bin`

The selected file is 12732 bytes.  37 packets were created.  A complete file transfer should take 37*1.4 seconds = 51.8 seconds (less than 1 minute)

3. A small Python script was created ([ssdv_test](https://github.com/silver-sat/Radio_Software/blob/main/gnuradio/ssdv_test.py)) which pushes the packets created in step 2 through the payload serial port.  Do not run the program just yet, we need to make sure the receiver is ready.

4. Using the provided gnu radio companion flow ([silversat receiver](https://github.com/silver-sat/Radio_Software/blob/main/gnuradio/silversat_receive.grc)), set the output file block to an appropriate location and start the flowgraph. 
[Flowgraph pdf](https://github.com/silver-sat/Radio_Software/blob/main/gnuradio/silversat_receive.pdf)

Alternatively, if you have a Silversat Ground Radio, you can simply capture the packets using this script [SSDV_File_Capture](https://github.com/silver-sat/Radio_Software/blob/main/gnuradio/ssdv_file_capture.py).  Use the following command (captures to capture.bin in your home directory):

`python3 ssdv_file_capture.py -o ~/capture.bin`

Also note that you may have to modify rc.local on the Raspberry Pi (on the Ground radio) to disable tncattach.

5. Run the Python program from step 3.  The Python script will begin sending out packets with 1.3 seconds of delay between packets.  
The delay was set to account for the limitations of the receiver and Raspberry Pi.  This will require more investigation, but may be due to the size of the buffers in the PLUTO SDR block.

6. When the packets were done transmitting, look at the file size of the file identified in step 4 to verify something was received.

7. The received packets are IL2P encoded.  They also contain the one byte "command" field used by the Radio to route packets to the appropriate endpoint.  The command field is always 0x00 indicating that they are bound for the Ground Station data port.  

The following: [il2p parser for gnu radio](https://github.com/silver-sat/Radio_Software/blob/main/gnuradio/il2p_parser.py) was created to identify the sent packet boundaries, and then decode, correct or tag bad IL2P packets, and then write the corrected payload packets to a file.

`python3 il2p_parser.py -i "input_file" -o "output_file"`

8. With that complete, the file is ready for processing by the ssdv software we used in step 2.  This will create the recovered jpg.  Example command:

`./ssdv -d -l 195 ~/RadioSoftware/received_packets.bin output.jpeg`

![output](https://github.com/user-attachments/assets/9bb4497d-9af1-4ec6-b0af-7190ed3c167b)

The receiver was consistently dropping the first packet, but that turned out to be a bug in my send script (you actually have to send the file if you want to receive it!).  The gnu radio setup is not limited to ssdv image packets.  Silversat commands such as "send callsign" are also captured and written out without issue.