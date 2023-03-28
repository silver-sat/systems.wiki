[Silversat Comms Definition](https://docs.google.com/document/d/1Vwpk0ab0HoC62mU7A1fQwpmhmtmZO0VwPtXjQipe0v0/edit?usp=sharing) - describes radio parameters, formats, and local configuration commands

[Avionics-Payload ICD](https://docs.google.com/document/d/1aGkV3BDZhw_yTU8WJpb3J1Qv9js1h42g4-0G7wGygpc/edit?usp=sharing)

## Remote Commands
Communication between the Ground Station and Avionics use the following command set:
 ### Change satellite state:
 * SRC: SetClock: subsumes SetTime: set realtime clock
 * SBI: BeaconSP: set beacon spacing
 * SPT: PicTimes: set times for photos
 * CPT: ClearPicTimes: empty PicTimes queue
 * URC: UnsetClock: change the realtime clock status to unset for testing

 ### Get satellite state:
 * GRC: ReportT: subsumes GetTime: reply with realtime clock setting
 * GPT: GetPicTimes: reply with picture schedule
 * GTY: GetTelemetry: reply with telemetry
 * GPW: GetPower: reply with power status
 * GPC: GetPhotos: reply with number of photos
 * GRS: GetComms: reply with Radio Board status
 * GBI: GetBeaconInterval: reply with beacon interval

 ### Invoke satellite operation:
 * NOP: NoOperate: subsumes Ping: acknowledge
 * STP: SendTestPacket: reply with test message
 * PYC: PayComms: subsumes Begin tweet : start payload in communications mode
 * TSL: TweeSlee: subsumes Halt: stop communicating
 * WDG: ExternalWatchdog: force watchdog timeout (reset SAMD21)
 *
 ### Invalid and unknown commands
 * INV: invalid
 * UNK: unknown

 ### Radio commands:
 * RMF: ModifyFrequency: modify radio frequency
 * RMM: ModifyMode: modify radio mode
 * RAF: AdjustFrequency: adjust radio frequency temporarily
 * RTC: TransmitCW: transmit carrier wave
 * RBR: BackgroundRSSI: radio background rssi
 * RCR: CurrentRSSI: radio current rssi
 * RST: SweepTransmitter: radio sweep transmitter
 * RSR: SweepReceiver: radio sweep receiver
 * RQR: QueryRegister: radio query register

 ### Deprecated commands:
 * halt, see TweeSlee
 * s_call_sig deprecated
 * g_call_sig, deprecated

Everything is sent as UTF-8 text, blank separated.

SetClock and PicTimes take six arguments: year, month, day, hour, minute, second
BeaconSp takes one argument: the interval in seconds