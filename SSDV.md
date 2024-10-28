Silversat has implemented a Slow Scan Digital Video mode derived from the system described here: [UKHAS wiki](https://ukhas.org.uk/doku.php?id=guides:ssdv)
Payload size was adjusted to the maximum allowed by the Silversat Radio using the IL2P protocol.
Since the IL2P protocol provides RS(255,239) encoding, the FEC bytes were not included in the SSDV packets.  The sync byte was limited to 1, because IL2P provides frame synchronization.

# Proof of Concept System and Results
We assembled a proof of concept system using the configuration shown below:
![Screenshot 2024-10-28 141030](https://github.com/user-attachments/assets/da757950-5a68-4cb6-914d-748b075d44be)
