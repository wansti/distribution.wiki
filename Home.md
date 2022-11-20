# Bluetooth Audio Test Matrix
Since bluetooth is infamously unreliable I'm putting together a few test results with various headphones. Please feel free to submit your own as it would greatly help to identify issues and fix them.

| JELOS Device  | JELOS Version | Bluetooth Device | Codec(s) | Test Results |
|:-------------:|:-------------:|:----------------:|:-----:|:-------|
| RG353V        | 20221114 | Jaybird X3       | AAC   | Connects but does not play any audio.<br>Worked with previous JELOS version. |
| RG351V (+dongle) | 20221114 | Jaybird X3       | AAC   | Connects but does not play any audio. |
| RG353V        | 20221114 | Sennheiser PXC 550-II | AAC, aptX | No issues, connects and works fine. |
| RG353V        | 20221114 | Sennheiser Momentum TW3 | aptX | Occasionally crashes the bluetooth daemon after exiting a game (reboot/reconnect required). Can be fixed by updating bluez to version 5.66.<br>No audio issues.
| RG351V (+dongle) | 20221114 | Sennheiser Momentum TW3 | aptX | Same as above (disconnects seem to happen more frequently). Also fixed with bluez update. |
| RG353V        | 20221114 | Sony WH-1000XM3 | LDAC | **Very** minor audio stutters with "mobile" (330kbps) and "standard" (660kbps) quality profiles. Best results achieved with "standard" and adaptive bit rate.<br>"High" (990kbps) quality profile has significant impact on emulator performance and is not recommended.<br>No connectivity issues. |
| RG351V (+dongle) | 20221114 | Sony WH-1000XM3 | LDAC | Same as above. |



## How to pair your headset
Use the pairing function from the "Controller & Bluetooth Settings" menu in Emulation Station. Once your headset is paired it will appear as an option in the "System Settings" -> "Audio Device" menu.

## How to change codec settings
If you run into issues playing audio from your headset you can try playing with the codec configuration options for BlueALSA. A list of command line parameters can be found here: https://github.com/Arkq/bluez-alsa/blob/master/doc/bluealsa.8.rst. On the device they are read from `/storage/.cache/services/bluealsa.conf` (restart required after change).

## Known Issues

* Disconnects are not handled gracefully by JELOS at this point. If you disconnect your headset without first switching back to the default audio device, you won't get any audio until you reboot.

* Occasional crashes of the bluetooth daemon after exiting a game (see above). This happens since the last stable release (20221114) for unknown reasons and only with one particular headset I tested.<br>**Workaround**: Reboot (or turn off bluetooth and turn it back on again), then reconnect the headset.

* Does not work with the PCSX ReARMed32 Retroarch core for unknown reasons (no sound will play from this core).<br>**Workaround**: Use a different PSX core (e.g. PCSX ReARMed, SwanStation) when you want to play with a bluetooth headset.

* Headset volume can't be controlled with the console's volume buttons (they will still be mapped to the default card).<br>**Workaround**: Use the headset's hardware controls.
