❓ This article showcases two main formats for data reception from a micro mote.

### 🖼️ From the Python GUI

Output from the [Python GUI](https://github.com/ProgrammableMatterProject/pm-cli/blob/master/pm_gui_v1.17.py):
```
    2021-01-14 09:59:58 TC GUI version 3.3.7548.28509
    2021-01-14 09:59:58 Attaching to Gateway: 192.168.10.3
    2021-01-14 09:59:58 Gateway connected.
    2021-01-14 10:00:19 Sending Stop Measurement Command...
    2021-01-14 10:00:22 Stop Measurement Command sent.
    2021-01-14 10:00:22 [RX] Device ID 0504 "Operation Stopped" Batt: 80% Storage Count: 2
    2021-01-14 10:00:24 Sending TX Data Command...
    2021-01-14 10:00:27 TX Data Command sent.
    2021-01-14 10:00:27 [RX] Device ID 0504 "Data TX Start" Batt: 70% Storage Count: 2
    2021-01-14 10:00:28 [RX] Device ID 0504 "Data TX Calib"  Coefficient A: 240000 Coefficient B: 3750000
    Batch Calibration
    Temperature Range (C)	Batch Coefficient (AT+B)
    From	To	A	B
    0	100	1	0
    2021-01-14 10:00:31 [RX] Device ID 0504 "Data TX"  Temperature Data: 24,0041C, 24,0041C
    2021-01-14 10:00:31 [RX] Device ID 0504 "Bulk Data TX Finished" Batt: 70%  Data reception stats: 2/2 100,00%
    Data saved C:\Users\rtribhou\Documents\CubeWorks\datalog_0504_2021-01-14T10_00_27.csv
    Plot saved C:\Users\rtribhou\Documents\CubeWorks\datalog_0504_2021-01-14T10_00_27.pdf
```

![Paquet reçu et interprété par la GUI](https://cloud.femto-st.fr/nextcloud/index.php/apps/files_sharing/publicpreview/qRZZftHqH7Qif4k?x=2554&y=922&a=true&file=temperature%2520packet%2520gui.png&scalingup=0)

*Packet received and decoded by the GUI*

### 💻 From the Python CLI

Output from [m3_relay.py](https://github.com/ProgrammableMatterProject/pm-cli/blob/master/m3_relay.py) CLI:
```
    Collecting updates from server...
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 178604c10504bb0200000002
    Received: ��}��K@
    Received:     �1�@
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: f9ea00d00504bb0300000002
    Received: q�ĝ0pG@
    Received:     ��@
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 9c5201d1050403a980393870
    Received: �f���#J@
    Received:      H�@
    Received: 000000000000000000000000
    Received:
    Received:
    Received: 4bec02dd076707ac04f904f9
    Received: ��;y}+J@
    Received:      H�@
    Received: 567a03d30504bb0300000002
    Received: f�KxֶJ@
    Received:      %�@
    Received: 000000000000000000000000
    Received:
    Received:
```

![Paquet brut en hexadecimal non décodé](https://cloud.femto-st.fr/nextcloud/index.php/apps/files_sharing/publicpreview/mWHRTL4n6XCPjnd?x=2554&y=922&a=true&file=temperature%2520raw%2520packet.png&scalingup=0)

*Raw hexadecimal packet*