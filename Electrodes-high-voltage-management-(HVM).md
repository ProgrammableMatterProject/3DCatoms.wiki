❓ The goal here is to charge the voltage pumps that when connected to copper electrodes will release electrostatic forces allowing to latch with any conductive materials by electrostatic capacitive coupling. The network of pumps is embedded into a new High Voltage Management layer recently integrated to the same processor used with the previous TC110 and PGA system.

---

⚠️ **Programming-safe checklist**

*Please, follow these checkpoints before each attempt to program or handle the PGA.*

- [ ]  PGA socket VSS pin is wired to a wall GND or a power supply's GND output.
- [ ]  Power supply is on with only GND connected, and VCC disconnected.
- [ ]  Programmer is wearing a static-safe wristband connected to the same GND.
- [ ]  PGA socket sits on a static-safe mattress connected to the same GND.
- [ ]  Voltage output is still between 4 - 4.2 VDC.
- [ ]  Connect PGA pin C9 to the 4.2 supply before applying power to the system
- [ ]  Connect VCC to VBAT and wait ~40 seconds before programming if cannot use a source meter

⛔  Never touch the socket when VCC is connected to VBAT

---

# 0️⃣ **Setup configuration**

Components list:

1. PGA Socket
2. PGA with HVM
3. Antenna
4. Flexboard mounting board
5. ICE Board
6. Gateway
7. Power Supply

![From left to right: (1) (2) (3) (4) (5) Not in frame: (6) (7)](https://services-stgi.pu-pm.univ-fcomte.fr/visiblesim/images/wikis/pga_pmu_demo.jpg)

From left to right: (1) (2) (3) (4) (5) Not in frame: (6) (7)

# 1️⃣ **Power supply**

1. Make sure the PGA is correctly connected on a socket, PGA's coordinates much match the socket's written on its black enclosure. Then switch the socket's handle in lock position. You can also directly connect to the PGA’s pins without using the socket at all.
2. Take a bench top power supply and disconnect cables from outputs to avoid current spike when turned on, otherwise it could damage the PGA.
3. Connect the ground to an anti-static mat and a grounding strap. As PGA are not enclosed in epoxy they are exposed to electrostatic damages, the electrodes pads on the HVM layer is specifically sensitive to ESD/EOS damage. Please consider using a ionizer device in your work area such as the [Keyence SJ-F5000](https://www.keyence.fr/products/static/ionizer/sj-f2000_5000/models/sj-f5000/).
4. Turn it on and set it to output **4.2 VDC**.
5. Connect a wire between **VGOC** pins on the *ICE board* and the *PGA socket*
6. Connect the power supply ground across **VSS** *(PGA)* and **GND** *(ICE)*, **THEN** the positive output to **VBAT***(PGA)*
7. It is recommended making a direct ground connection from the ICE board to the PGA. While they all are the same ground, it's best to have a dedicated signal and return connection for VGOC.

⚠️ Use insulated end connector to avoid shorts

![PGA socket coordinates](https://services-stgi.pu-pm.univ-fcomte.fr/visiblesim/images/wikis/pga%20socket.jpg)

*PGA socket coordinates*

| Signal | Pin # | Pin Coord | Comment |
| --- | --- | --- | --- |
| VBAT_STK | 47 | B10 | connect to external 4.2V supply |
| VBAT | 48 | B9 | positive terminal of internal 4.2V battery - don’t use (can’t power this system properly due to wrong HRV) |
| V3P6_PMU | 50 | B8 | ~3.6V internal supply for observation only |
| V1P2_STK | 51 | A9 | ~.2V supply: must be connected to V1P2_PMU |
| V1P2_PMU | 52 | A8 | see above |
| V0P6_STK | 53 | B7 | ~.6V supply: must be connected to V0P6_PMU |
| V0P6_STK | 54 | A7 | see above |
| DOUT | 55 | A6 | mbus data out signal |
| VSS | 56 | B6 | system ground |
| COUT | 57 | A5 | mbus clock out signal |
| VGOC | 58 | B5 | wired GOC programming signal |
| EL- | 59 | A4 | negative electrode, connect to a flexboard pin on the mounting board |
| EL+ | 61 | A3 | positive electrode, connect to a flexboard pin on the mounting board |
| VBAT_HRV | 46 | C9 | drive this to ~VBAT_STK level w/separate external supply in order to see “real” VBAT_STK current on other supply. To avoid flaky behavior connect to external 4.2V supply. ✳ |

✳️ A version of the harvester chip was used that has a very high leakage current associated with it. The system still functions fine when powered externally but the current is so high, it can't run from the integrated battery. I found a workaround where, by removing a bond wire connecting the harvester and connecting it instead to pin C9, I could then observe "true" supply current by driving pin C9 to a separate 4.2V supply. If pin C9 is left unconnected, it ends up pulling current from the PMU's 1.2V supply. That current can be high enough to disrupt proper system operation. But it will often work fine too.*

# 2️⃣ **Flashing the PRC's firmware**

🔄 To program a PGA, you use `m3_ice` library (github link below). Download and then update the m3_common.py file on your computer with the version below that differs from the one initially used with the TC110 system. To run commands below you can use `m3_ice` or the absolute path to your installation folder.

---

⬇️ [_download package_](https://github.com/mbus/m3-python) ⬇️ [_download file_](https://services-stgi.pu-pm.univ-fcomte.fr/visiblesim/files/3dcatoms/m3_common.py)

⬇️ [_download package_](https://github.com/ProgrammableMatterProject/3DCatoms) or ⬇️ [_download file_](https://services-stgi.pu-pm.univ-fcomte.fr/visiblesim/files/3dcatoms/prgmat_demo.hex)

As a PGA does not embed a battery layer, memory is lost when powered down. So first thing to do after powering up is to flash the RAM with a program. Binary file size should not be more than 8192 bytes (RAM size). On the PGA flashing can only be performed with "wired GOC" unless it includes a light sensor, allowing flashing with an external USB lamp or LED. In both cases, you can use respectively `goc` and `goc --led=ir` options.

→ `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 flash prgmat_demo.hex`

`-d` is **GOC_delay** | `-g` is **GOC_speed**

Use **60** or **80** when programming for the first time after power-cycling, or during the soft/hard reset timeout after triggering the watchdog timer.

Use **60** for trigger commands and reprogram systems when the frequency divider setting in the code has been executed.

They both depend of what frequency the processor is running at. You can find more information inside ***MBus and M3 Processor Layer Family*** documentation.

⚠️ All commands in 2️⃣ must have **goc option** `--led=ir` if programming an enclosed TC110 unit from the [base station](../../pm-firmware/wiki/(Re)program-systems-for-PGA#0%EF%B8%8F%E2%83%A3-setup-configuration). See [Interact with the TC110 (CLI)](https://github.com/ProgrammableMatterProject/pm-cli/blob/master/README.md) for complete commands list.

Once you will have updated the gateway, you can test if the system is correctly programmed, using a source meter, or ammeter, or sending a trigger to the system that radios out a message. If you receive it on the gateway (putty console) it means the system is programmed.

→ `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C D0000003` *you should receive 3 packets.*

# 3️⃣ **Update gateway**

The gateway is running the receiving application automatically at startup, configured to listen to the TC110 systems. In order to read from the PRGMAT version, we need to stop this app and run it with different CFO and SFO.

On the Gateway

1. Download and install [CP210x USB to UART Bridge](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) driver
2. Connect the DBG port on the CubiSens Gateway to your computer (Mini to USB-A)
3. Establish root session over serial connection type to 115200 baud with Putty (Windows)
4. Run `supervisorctrl status`. Look for a process called "cwradio" or similar in the response.
5. Stop cwradio with `supervisorctrl stop cwradio`
6. Run the receiving application with the following command line `./tstack_adrv9361_gateway_test --freq 900e6 --sfo-freq 245e3 --verbose --en-crc-check --no-corr-log --no-decode-log`

Note: CFO and SFO value depend of your system as for instance :

| PGA # | CFO (MHz) | SFO (KHz) |
| --- | --- | --- |
| 3 | 904 | 237 |
| 6 | 896 | 233 |

# **4️⃣ Charging the electrodes for latching**

❓ Here you need to connect the PGA electrodes pins to the mounting board pins (no polarity) and use an aluminium foil of 19 x 8 mm folded in 2 x 8 mm. The flexboard is wirebonded to the mounting board through metal pins. Flip over the mounting board and gently depose the foil on the longest part of the flexboard, then slowly flip it back, repeat this step if the foil does not “stick” to the electrodes. Follow the steps below to latch / unlatch the foil from the flexboard.

---

[Live demo on Youtube](https://youtu.be/3NWMPvrIyeM)

## Power

1. [Power the system](https://github.com/ProgrammableMatterProject/3DCatoms/wiki/Electrodes-high-voltage-management-(HVM)#1%EF%B8%8F%E2%83%A3-power-supply)
2. Wait for ~40 secondes
3. [Flash the firmware](https://github.com/ProgrammableMatterProject/3DCatoms/wiki/Electrodes-high-voltage-management-(HVM)#2%EF%B8%8F%E2%83%A3-flashing-the-prcs-firmware)
4. Trim system’s CFO → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C F0003FFF`
*There is a way to trim SFO if you'd like to receive from both on the same gateway. It requires some simple code changes that I can send if you are interested. This is writing 3FFF to the tuning cap bank for CFO in the radio layer. You don't need to write anything for SFO.*
5. [Update the gateway](https://github.com/ProgrammableMatterProject/3DCatoms/wiki/Electrodes-high-voltage-management-(HVM)#3%EF%B8%8F%E2%83%A3-update-gateway)
6. Trigger and read packet → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C D0000003`

## Charge

1. Write HVM register 0xA to configure what voltage appears on electrode P11 (the positive one we're using) → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C A0FFE000`
2. Start the charge pump with writes to HVM regs 0 and 1. Note that the electrode won't charge yet as it hasn't been connected to the charge pump. Give the charge pump ~30s to initialize/charge  
→ `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C 00000086`
→ `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C 10000333`
3. Next, write to HVM reg 2 to connect the charge pump to P11 → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C 20000800`
4. Using just the positive electrode, you should be able to get ~80V across the electrodes. To get 110-110V, you must also charge the negative electrode. To try the negative electrode add 
→ `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C B0800000` to step 1.

## Discharge

1. Use → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C B0800000` to discharge the negative electrode. Use both → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C 30800000` and → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C 40C00000` to discharge the positive electrode.
2. To re-enable the electrodes use → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C 30000000` and → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C 40000000` to re-enable P11 and → `m3_ice -y -s COM5 goc -d 0.5 -V5 -g 60 message 0000008C B0800000` to re-enable N11.