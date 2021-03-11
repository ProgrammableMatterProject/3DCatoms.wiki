:question: The goal here is to program a tstack (flash a new firmware) without taking any risk of leaving the program in a blocking state, thanks to the ability of rebooting the whole system to reset it. Which means to be able to do so there is no embedded battery to the system. That is why we are using a PGA socket which is different from the the epoxy enclosed TC110 unit. While the former is for pure development purpose, the latter will receive the released version of the firmware.

---

### 0️⃣ Setup configuration

Components list:
1. PGA Socket
2. PGA
3. ICE board
4. Base station
5. Power Supply

![PGA lab setup](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/12a4d743-6a80-425d-a648-619bbda70508/M3_PGA_Setup_2021.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210311%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210311T105241Z&X-Amz-Expires=86400&X-Amz-Signature=8e2ac4724dc4c9d35d18050cf0aabb2f6a3b9fd250537b449cbf5994e64050ff&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22M3_PGA_Setup_2021.jpg%22)
*Platform setup involving a base station (connected to a gateway), and ICE board and a PGA socket with Tstack layers DC powered with 4.2V*

### 1️⃣ Power supply

1. Take a bench top power supply and disconnect cables from outputs to avoid current spike when turned, it could damage the PGA.
2. Connect the ground to an anti-static mat and wristband. As PGA are not enclosed in epoxy they are exposed to electrostatic damages.
3. Turn it on and set it to output **4.2 VDC**. 
4. Connect the power supply ground across **VSS** _(PGA)_ and **GND** _(ICE)_, **THEN** the positive output to **VBAT**_(PGA)_
5. Connect a wire between **VGOC** pins on the _ICE board_ and the _PGA socket_
6. It is recommended making a direct ground connection from the ICE board to the PGA. While they all are the same ground, it's best to have a dedicated signal and return connection for VGOC.


```
Pad	Pin #	Pin Coord
VBAT	4	C1
VGOC	6	D1
VSS	10	F2
```

### 2️⃣ Flashing the PRE's firmware

As a PGA does not embed a battery layer, memory is lost when powered down. So first thing to do after powering up is to flash the RAM with a program.

→ `m3_ice -y -s COM24 goc -d 0.5 -V3 -g 60 flash Tstack_ondemand_v6.5.hex`
⬇️ [_download package_](https://github.com/mbus/m3-python) ⬇️ [_download file_](https://cloud.femto-st.fr/nextcloud/index.php/s/QQn4nMJ4p58SESW)

### 3️⃣ Update radio

It is common that radio transmitter center frequency on the chip shift, so it is required to change that CFO to **204.7 MHz** approximately, before sending any trigger. Otherwise you would not be able to read the answer back. If this frequency does not work for you, try several ones starting from 0XFFFF, taking into account thw actual field is only 14 bits, so the upper two 1's in FFFF would be irrelevant.

→ `m3_ice -y -s COM24 goc -d 0.5 -V3 -g 25 message 0000008C 220007FF`

_`0x8C` is the GOC wakeup trigger, `0x22` is the code tag corresponding to CFO update, and `0x07FF` the frequency_

### 4️⃣ Sending and receiving 

Commands below trigger actions when received by the chip on VGOC. The answer, if any, is sent back on a different medium i.e. RF (hence the update we made above). The embedded SRR (Short Radio Range) layer is readable at 5 cm max. That is why the PGA should be on top of the base station, facing down towards the reception antenna on the base station _(see picture above)_.

Retrieve chip ID → `m3_ice -y -s COM24 goc -d 0.5 -V3 -g 25 message 0000008C 20000000`

Checking battery level → `m3_ice -y -s COM24 goc -d 0.5 -V3 -g 25 message 0000008C 03001000`
