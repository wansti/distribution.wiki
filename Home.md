# Bluetooth Audio Test Matrix
Since bluetooth is infamously unreliable I'm putting together a few test results with various headphones. Please feel free to submit your own as it would greatly help to identify issues and fix them.

| JELOS Device  | Bluetooth Device | Codec(s) | Test Results |
|:-------------:|:----------------:|:-----:|:-------|
| RG353V        | Jaybird X3       | AAC   | Connects but does not play any audio.<br>Worked before JELOS 20221114. |
| RG353V        | Sennheiser PXC 550-II | AAC, aptX | No issues, connects and works fine. |
| RG353V        | Sennheiser Momentum TW3 | aptX | Occasionally crashes the bluetooth daemon after exiting a game (reboot/reconnect required).<br>No audio issues. |
| RG353V        | Sony WH-1000XM3 | LDAC | **Very** minor audio stutters with "mobile" (330kbps) and "standard" (660kbps) quality profiles. Best results achieved with "standard" and adaptive bit rate.<br>"High" (990kbps) quality profile has significant impact on emulator performance and is not recommended.<br>No connectivity issues. |

## How to pair your headset
Use the pairing function from the "Controller & Bluetooth Settings" menu in Emulation Station. Once your headset is paired it will appear as an option in "System Settings" -> "Audio Device".

## How to change codec settings
If you run into issues playing audio from your headset you can try playing with the codec configuration options for BlueALSA. A list of command line parameters can be found here: https://github.com/Arkq/bluez-alsa/blob/master/doc/bluealsa.8.rst. On the device they are read from `/storage/.cache/services/bluealsa.conf` (restart required after change).
