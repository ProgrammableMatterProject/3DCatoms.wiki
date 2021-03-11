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

![Paquet reçu et interprété par la GUI](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/bcb75d19-4d20-424a-a91c-b682f683c551/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210308%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210308T185328Z&X-Amz-Expires=86400&X-Amz-Signature=756161c191aec291432dcc406116610c27f510ac66148d74ccf381ba03993bf0&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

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

![Paquet brut en hexadecimal non décodé](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/979a7634-1ec2-438e-98b4-c1f4d43cce6a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210308%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210308T185608Z&X-Amz-Expires=86400&X-Amz-Signature=3874b7da297bdf10dbe5d70108e02e3ed84bb3b2626119ffe824af1faa352fb8&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

*Raw hexadecimal packet*