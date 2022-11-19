# Bluetooth Audio Test Matrix


| JELOS Device  | Bluetooth Device | Codec(s) | Issues |
|:-------------:|:----------------:|:-----:|:-------|
| RG353V        | Jaybird X3       | AAC   | Connects but does not play any audio.<br>Worked before JELOS 20221114. |
| RG353V        | Sennheiser PXC 550-II | AAC, aptX | Works without issues. |
| RG353V        | Sennheiser Momentum TW3 | aptX | Occasional disconnects after exiting a game.<br>No audio issues. |
| RG353V        | Sony WH-1000XM3 | LDAC | **Very** minor audio stutters with low and medium quality profiles.<br>High quality profile has significant impact on emulator performance.<br>No connectivity issues. |