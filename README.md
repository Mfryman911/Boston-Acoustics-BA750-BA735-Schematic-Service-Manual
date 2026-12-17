[README.md](https://github.com/user-attachments/files/36516142/README.md)
# Boston Acoustics BA750 / Digital BA735 — Reverse-Engineered Schematic, BOM & Service Manual

Complete schematic capture, Bill of Materials (BOM), connector pinout, Theory of Operation, and bench troubleshooting guide for the **Boston Acoustics BA750** 2.1 powered speaker system (also applicable to the OEM Gateway **Digital BA735** S/PDIF coaxial model, which shares the same main PCB layout and chipset).

## Repository & Archive Contents
* **`BA735_Schematic_12-16-26_V16.pdf`** — Full A1 vector schematic diagram (KiCad 10.0.8, Rev R16).
* **`BA735_Schematic_12-16-26_V16.kicad_sch`** — Native KiCad schematic source file.
* **`BA735_BA750_BOM.csv`** — Complete verified Bill of Materials (`190` total components across `74` line items).
* **`BA735_BA750_Netlist.net`** — Full electrical netlist export (`139` verified nets).

---

## 1. System Overview
The **Boston Acoustics BA750** is a 2.1-channel self-powered speaker system housed inside the subwoofer enclosure. The main PCB integrates a coaxial S/PDIF digital audio receiver, a 24-bit stereo D/A converter, a DC-controlled preamp/tone stage, active op-amp bass-summing and crossover filters, discrete mute/pop-suppression logic, and a hybrid 2.1 power amplifier.

### Signal Flow Summary
1. **Digital Audio Front-End (`U2`, `U1`):** Coaxial S/PDIF audio enters via `J2` into a **CS8414** digital audio interface receiver (`U2`), which recovers clocks and serial audio data (`MCK`, `SCK`, `SDATA`, `FSYNC`) for the **CS4334** 24-bit stereo D/A converter (`U1`).
2. **Preamp & DC Tone/Volume Control (`U3`):** Stereo analog audio from `U1` passes through shunt-mute transistors (`Q1`, `Q2`) into an **LM1036M** dual DC-controlled tone, volume, and balance IC (`U3`). All user volume and loudness adjustments are controlled via DC voltages from the 9-pin satellite pod (`J1`).
3. **Active Crossover & Subwoofer Level (`U5`, `U6`, `VR1`):** A **TL084** quad JFET op-amp (`U5`) and **TL082** dual JFET op-amp (`U6`) condition the stereo satellite channels while summing and low-pass filtering L+R bass through the onboard **100 kΩ** subwoofer level potentiometer (`VR1`).
4. **Mute & Pop-Suppression Logic (`Q1`–`Q7`):** Discrete NPN (`MMBT3904`) and PNP (`MMBT3906`) transistors coordinate turn-on delay, fast turn-off muting, and S/PDIF unlock muting across both the DAC shunt switches (`Q1`, `Q2`) and the power amplifier (`U4` Pin 14).
5. **Power Amplification (`U4`):** A **TDA1554Q** power amplifier (`U4`) drives the left and right satellite speakers in single-ended mode (`Out_1`, `Out_2` via `C30`, `C34`) and drives the internal subwoofer in a Bridged-Tied Load (BTL) configuration (`Out_3`, `Out_4`).

---

## 2. Power Supply & Voltage Regulation

### AC Input, Rectification & Main Rail (`J5`, `FUSE1`, `D2`/`D3`/`D5`/`D7`, `C59`)
* **Transformer Input (`J5`, `FUSE1`):** Low-voltage **16 VAC** enters through barrel jack `J5` (bypassed by `C71` and `C72`), protected in series on Pin 2 by a **3.125 A slow-blow fuse (`FUSE1`)**.
* **Full-Wave Bridge Rectifier (`D2`, `D3`, `D5`, `D7`):** Four discrete rectifier diodes form a full-wave bridge that converts the incoming 16 VAC into unregulated pulsing DC.
* **Bulk Filtering (`C59`):** A **3300 µF / 25 V** electrolytic capacitor (`C59`) filters the rectified output into the primary unregulated main rail (**~14.9 V DC**), which directly supplies the `TDA1554Q` power amplifier (`U4` Pins 5 and 13).
* **Power Indicator (`D1`, `R13`, `R14`):** Two series **115 Ω** resistors (`R14` and `R13`) drop current from the main +14.9 V rail to drive the status LED (`D1`).

### Secondary Rails & +5 V Digital Regulation (`U7`)
* **Decoupled Analog Rails:** Branching off the main +14.9 V rail, bulk decoupling capacitors (`CB201` and `CC201` at **470 µF / 25 V**; `C60` at **220 µF / 25 V**) stabilize the analog rail feeding the op-amp bias and mute control circuits.
* **+5 V Digital Regulator (`U7`, `R47`, `C74`, `C51`, `C1`):** Main rail voltage drops through a **150 Ω / 3 W** power resistor (`R47`, filtered by `C74` **100 µF / 25 V**) into Pin 3 (`IN`) of an **LM78L05ACZ** linear regulator (`U7`). Pin 1 (`OUT`) outputs a regulated **+5.0 V DC** rail (bypassed by `C51` **100 µF / 16 V**, `C1` **10 µF / 16 V**, `C49`, and `C75`) exclusively powering the digital receiver (`U2`), DAC (`U1`), and the `Q3`/`Q4` mute-sensing stages.

---

## 3. Digital Audio Front-End (`U2` CS8414 & `U1` CS4334)

### Coaxial S/PDIF Receiver (`U2` CS8414)
* **Coaxial Input Network (`J2`, `F1`, `R10`, `C65`, `C8`, `C10`):** Digital S/PDIF audio enters on coaxial RCA jack `J2` (Pin 1), passes through ferrite bead `F1`, and is terminated to ground via **24 kΩ** (`R10`) and `C65`. Capacitor `C8` couples the signal into **Pin 9 (`RXP`)**, while **Pin 10 (`RXN`)** is AC-bypassed to ground through `C10`.
* **PLL Loop Filter (`Pin 20`, `R3`, `C2`):** The internal Phase-Locked Loop (PLL) stabilizes clock recovery through **470 Ω** resistor `R3` and capacitor `C2` connected between **Pin 20 (`FILT`)** and ground.
* **Hardware Mode Strapping:** `U2` operates in standalone hardware mode:
  * **Pin 23 (`M0`)** is tied directly to ground.
  * **Pin 24 (`M1`)** is pulled up to **+5 V** through **10 kΩ** (`R1`).
  * **Pins 17 & 18 (`M3`, `M2`)** are tied together.
  * **Pin 16 (`SEL`)** is pulled up to **+5 V** through **10 kΩ** (`R2`).
  * Unused status/format pins (`1–6`, `13`, `14`, `15`, `25`, `27`) are left unconnected.
* **Digital Unlock Detection (`Pin 28` `VERF` → `Q4`):** **Pin 28 (`VERF`)** outputs an error/unlock flag through **20 kΩ** (`R82`) to the base of NPN transistor **`Q4` (`MMBT3904`)**. When S/PDIF lock is lost, `Q4` conducts from the +5 V rail (`Pin 3`) to its emitter (`Pin 2`, bypassed by `C78` **220 µF / 25 V** and `R81` **3.9 kΩ**), feeding **2.0 kΩ** (`R70`) and **3.9 kΩ** (`R71`) to turn on shunt transistors `Q1` and `Q2`.

### Serial Audio Bus & Stereo DAC (`U1` CS4334)
* **I²S / Serial Interface:** Recovered clocks and audio data transfer from `U2` to `U1` through **330 Ω** series damping resistors:
  * `U2` Pin 19 (`MCK`) → **`R62` (330 Ω)** → `U1` Pin 4 (`MCLK`)
  * `U2` Pin 12 (`SCK`) → **`R64` (330 Ω)** → `U1` Pin 2 (`~DEM/SCLK`)
  * `U2` Pin 26 (`SDATA`) → **`R63` (330 Ω)** → `U1` Pin 1 (`SDATA`)
  * `U2` Pin 11 (`FSYNC`) → **`R65` (330 Ω)** → `U1` Pin 3 (`LRCK`)
* **Analog Outputs & Shunt Muting (`U1` Pins 5 & 8, `C6`, `C9`, `Q1`, `Q2`):**
  * **Left Channel (`AOUTL`, Pin 8):** Referenced to ground via **`R68` (267 kΩ)** and AC-coupled through **`C6` (3.3 µF / 50 V)** to the collector of shunt transistor **`Q1` (`MMBT3904`)** (via `R6` **10 kΩ**).
  * **Right Channel (`AOUTR`, Pin 5):** Referenced to ground via **`R69` (267 kΩ)** and AC-coupled through **`C9` (3.3 µF / 50 V)** to the collector of shunt transistor **`Q2` (`MMBT3904`)** (via `R7` **10 kΩ**).
  * Bias resistors `R5` (**10 kΩ**), `R8` (**10 kΩ**), `R77` (**1 kΩ**), `R78` (**4.99 kΩ**), `R79` (**1.0 kΩ**), and `R80` (**10.0 kΩ**) hold the audio lines centered until `Q1` and `Q2` clamp both channels to ground during mute or S/PDIF unlock conditions.

---

## 4. Preamp, Tone, Volume & Balance Control (`U3` LM1036M)

### Supply, Reference & Audio Path
* **Supply & Bypassing:** `U3` receives its DC supply on **Pin 11 (`SUPPLY_VOLTAGE`)** (bypassed by `C12`, `C54`, `C73` **10 µF / 16 V**, and diode `D4`), with **Pin 1 (`INTERNAL_SUPPLY_DECOUPLE`)** decoupled by **`C20` (`47 µF / 16 V`)** and **Pins 10 & 20 (`GND`)** grounded.
* **Internal Zener Reference (`Pin 17`):** **Pin 17 (`ZENER_VOLTAGE`)** provides a regulated ~5.4 V reference (bypassed by `C999`) for the DC control networks.
* **Stereo Inputs & AC Bypass:**
  * **Channel 1:** Enters **Pin 2 (`INPUT_1`)** via `C21`; **Pin 5 (`AC_BYPASS_1`)** is decoupled by **`C19` (`10 µF / 16 V`)**.
  * **Channel 2:** Enters **Pin 19 (`INPUT_2`)** via `C41`; **Pin 16 (`AC_BYPASS_2`)** is decoupled by **`C18` (`10 µF / 16 V`)**.
* **Tone-Shaping Capacitors:**
  * **Treble:** `C16` on **Pin 3 (`TREBLE_CAPACITOR_1`)** and `C13` on **Pin 18 (`TREBLE_CAPACITOR_2`)**.
  * **Bass:** `C15` on **Pin 6 (`BASS_CAPACITOR_1`)** and `C14` on **Pin 15 (`BASS_CAPACITOR_2`)**.
* **Preamp Outputs (`Pin 8`, `Pin 13`):**
  * **Pin 8 (`OUTPUT_1`)** feeds the Channel 1 filter stage through `C47` and jumper `R102` (`0 Ω`) → `C26`.
  * **Pin 13 (`OUTPUT_2`)** feeds the Channel 2 filter stage through `C46` and `C31`.

### DC Control Inputs & 9-Pin Satellite Interface (`J1`)
* **Master Volume (`Pin 12`):** Controlled by DC voltage from **Pin 6 of `J1`** through ferrite bead **`F7`**, **`R35` (47.0 kΩ)**, and filter capacitor **`C43`**.
* **Treble Preset (`Pin 4`):** Set via **`R903` (47.0 kΩ)** (connected to `J1` Pin 2) and filter capacitor **`C44`**.
* **Bass Preset (`Pin 14`):** Set via resistive divider **`R40` (47 kΩ)**, **`R57` (75 kΩ)**, **`R59` (75 kΩ)**, and capacitor **`C42`**.
* **Balance (`Pin 9`):** Biased via **`R34` (47 kΩ)**, **`R33` (47 kΩ)**, **`R41` (24 kΩ)**, and **`C35`**.
* **Loudness Compensation (`Pin 7`):** Connects through **`R104` (0 Ω)** to `Pin 17` (`ZENER_VOLTAGE`) and routes through ferrite bead **`F6`** and capacitor **`C70`** to **Pin 5 of `J1`**.

---

## 5. Active Crossover, Subwoofer Level & Mute Logic (`U5`, `U6`, `VR1`, `Q3`–`Q7`)

### Op-Amp Biasing & Satellite Conditioning (`U5` TL084)
* **Single-Supply Virtual Ground (`R66`, `R67`, `C63`, `C64`):** `U5` (`TL084`) and `U6` (`TL082`) run on a single positive supply (`V+` on `U5` Pin 4 and `U6` Pin 8; `V-` on `U5` Pin 11 and `U6` Pin 4 grounded). A resistive divider (**`R66` 64.9 kΩ** and **`R67` 64.9 kΩ**, bypassed by **`C63`** and **`C64` 1 µF / 50 V**) establishes the mid-rail virtual ground (`Vref`) tied to non-inverting inputs `U5` Pins 3, 10, and 12.
* **Satellite Signal Conditioning & Bass Extraction (`U5A`–`U5D`):**
  * **Channel 1 & 2 Buffers/Filters (`U5A`, `U5C`, `U5D`):** Precision RC networks—**`R15`, `R32` (75.0 kΩ)**, **`R22`, `R23`, `R38`, `R39` (56.2 kΩ)**, **`R25`, `R43` (28.0 kΩ)**, **`R26`, `R42` (1.43 kΩ)**, **`R27` (8.66 kΩ)**, and **`R103` (0 Ω)** with capacitors `C22`, `C23`, `C29`, `C36`, `C37`, `C40`, `C50`, and `C76`—high-pass filter the satellite audio and sum the low-frequency signal.
  * **Satellite Amp Drive (`R21`, `R24`, `C27`, `C32`):** Conditioned audio routes through series **11.5 kΩ** resistors (`R21`, `R24`) and coupling capacitors (`C27`, `C32`) into `U4` Pins 1 and 2.

### Subwoofer Level Control & Low-Pass Filter (`VR1`, `U6` TL082)
* **Subwoofer Gain Potentiometer (`VR1` 100 kΩ):** The summed bass signal passes through **`R44` (1998 Ω)** and **`C52`** into the onboard **100 kΩ** trimpot **`VR1`** (wiper `Pin 2` coupled through **`C48` 1 µF / 50 V** into `U4` Pins 16 and 17; `Pin 1` grounded; `Pin 3` tied to `C52` and `U6` Pin 2).
* **Active Low-Pass Stages (`U6A`, `U6B`):** Dual op-amp **`U6` (`TL082`)** shapes the subwoofer low-pass roll-off using **`R45` (2900 Ω)**, **`R48` & `R49` (20.0 kΩ)**, **`R50` (5.90 kΩ)**, **`R52` (29.4 kΩ)**, and **`R55` (154 kΩ)** alongside capacitors `C45`, `C56`, `C58`, `C61`, and `C62`.

### Mute & Pop-Suppression Logic (`Q3`, `Q5`, `Q6`, `Q7`)
* **Power-Up / Power-Down Control (`Q5`, `Q7` MMBT3906 PNP; `Q3`, `Q6` MMBT3904 NPN):**
  * PNP transistor **`Q5`** monitors the main +14.9 V rail (`Pin 2` emitter) against the timing/bias network (`R60` **2.0 kΩ**, `R61` **39 kΩ**, `R74` **3.0 kΩ**, `R72` **33 kΩ**, `R73` **3.9 kΩ**) and NPN switch **`Q6`**.
  * PNP transistor **`Q7`** switches power to the op-amp supply bus (`U5` Pin 4, `U6` Pin 8) through series **39 Ω** resistors **`R106`**, **`R4`**, and **`R107`**, clamped by diode **`D8`** and **200 Ω** (`R75`) to `J1` Pin 3.
  * NPN transistor **`Q3`** (`R84` **1.0 kΩ** from the +5 V rail, `R85` **180 Ω** to ground) monitors the satellite pod volume/power line (`J1` Pin 6 → `F7` / `C79` / `C998` via jumper **`R101` `0 Ω`** on its emitter). Its collector (`Pin 3`) ties directly to **`C80` (`100 µF / 25 V`)**, **`R60` (`2.0 kΩ`)**, **`R72` (`33 kΩ`)**, and **`U4` Pin 14 (`Mute`)**, pulling the power amplifier into mute when the satellite pod turns off or disconnects.

---

## 6. Power Amplifier (`U4` TDA1554Q) & Speaker Outputs

### Hybrid 2.1 Amplifier Configuration
* **Power & Ground:** Unregulated **+14.9 V DC** enters **Pins 5 and 13**, with high-current ground on **Pins 3, 7, and 11**.
* **Ripple Rejection (`Pin 4`):** **Pin 4 (`Ripple_Rejection`, ~7.24 V DC)** routes through zero-ohm jumper **`R105` (`0 Ω`)** to decoupling capacitor **`C33` (`100 µF / 16 V`)** to ground, suppressing power-supply hum inside `U4`.
* **Satellite Channels (Single-Ended `Out_1`, `Out_2`):**
  * **Channel 1 (`Out_1`, Pin 6):** Bypassed by `C66`, passed through ferrite bead **`F2`**, and AC-coupled through **`C30` (`1000 µF / 25 V`)** to **Pins 8 & 9** of the 9-pin satellite connector (`J1`).
  * **Channel 2 (`Out_2`, Pin 8):** Bypassed by `C67`, passed through ferrite bead **`F3`**, and AC-coupled through **`C34` (`1000 µF / 25 V`)** to **Pins 4 & 7** of `J1`.
* **Subwoofer Channel (Bridged-Tied Load `Out_3`, `Out_4`):**
  * **`Out_3` (Pin 10)** feeds **`J4` (`Sub Woofer -`)** through ferrite bead **`F5`** (bypassed by `C69`).
  * **`Out_4` (Pin 12)** feeds **`J3` (`Sub Woofer +`)** through ferrite bead **`F4`** (bypassed by `C68`).
  * **Zobel / Rail Damping (`R46`, `R51`, `R76`, `R83`):** Series **27 Ω** resistors (`R46`, `R51`, `R76`, `R83`) damp ultrasonic inductive transients across the amplifier stage.

---

## 7. Connector Pinouts & Bench Troubleshooting Guide

### Satellite 9-Pin Connector (`J1`) Pinout

| `J1` Pin | Connected Circuit / Net | Function |
| :--- | :--- | :--- |
| **Pin 1** | `Earth` | System / Audio Ground |
| **Pin 2** | `R903` (47.0 kΩ) → `U3` Pin 4 (`TREBLE_CONTROL`) | Treble / Satellite Control Input |
| **Pin 3** | `R75` (200 Ω) → `D8` / `R107` (Mute network) | Power / Standby / Mute Sense Line |
| **Pin 4** | `C34` (1000 µF / 25 V) ← `F3` ← `U4` Pin 8 (`Out_2`) | Satellite Audio Output 2 |
| **Pin 5** | `F6` → `C70` / `U3` Pin 7 (`LOUDNESS_CONTROL`) | Loudness Compensation Control |
| **Pin 6** | `F7` → `R35` (47.0 kΩ) → `U3` Pin 12 (`VOLUME_CONTROL`) & `R101` → `Q3` (E) | Master Volume & Standby Mute Control Input |
| **Pin 7** | `C34` (1000 µF / 25 V) ← `F3` ← `U4` Pin 8 (`Out_2`) | Satellite Audio Output 2 (Paralleled) |
| **Pin 8** | `C30` (1000 µF / 25 V) ← `F2` ← `U4` Pin 6 (`Out_1`) | Satellite Audio Output 1 |
| **Pin 9** | `C30` (1000 µF / 25 V) ← `F2` ← `U4` Pin 6 (`Out_1`) | Satellite Audio Output 1 (Paralleled) |

---

### Key DC Reference Voltages (Idle / Powered On)

| Test Point | Expected Voltage | Circuit Node / Function |
| :--- | :---: | :--- |
| **J5 (AC Input)** | **16.0 V AC** | Unrectified transformer input (before `FUSE1`) |
| **C59 (+)** | **~14.9 V DC** | Main unregulated rail (`U4` Pins 5 & 13) |
| **U7 Pin 3 (IN)** | **~14.9 V DC** | Input to 5 V regulator (after `R47` 150 Ω / 3 W) |
| **U7 Pin 1 (OUT)** | **+5.0 V DC** | Regulated digital rail (`U1` CS4334 & `U2` CS8414) |
| **U4 Pin 4** | **~7.24 V DC** | `TDA1554Q` ripple rejection (`R105` / `C33`) |
| **R66 / R67 Junction** | **~7.4 V DC** | Virtual ground (`Vref`) for `U5` (`TL084`) & `U6` (`TL082`) |
| **U3 Pin 17** | **~5.4 V DC** | `LM1036M` internal Zener reference |

---

### Common Faults, Cold Start-Up Failures & Diagnostic Checks

#### 1. 60 Hz / 120 Hz Power Supply Hum (Most Common Issue)
Almost every persistent hum complaint on the BA750 / BA735 traces back to aging, high-ESR electrolytic capacitors—most notably on the `TDA1554Q` ripple-rejection pin and main power rails:
* **Primary Suspect — `C33` (`100 µF / 16 V`, marked `100 16S 9P0`):** Connected to **`U4` Pin 4 (`Ripple_Rejection`, ~7.24 V DC)** via zero-ohm jumper **`R105` (`0 Ω`)**. On our bench unit, **`C33` was completely open**, which strips the `TDA1554Q` internal differential stages of ripple filtering and causes loud, persistent 120 Hz hum regardless of the volume knob setting.
* **Main Bulk & Secondary Rail Caps:** High ESR on the main **`C59` (`3300 µF / 25 V`)** filter capacitor or secondary rail decoupling electrolytics (**`CB201`, `CC201` `470 µF / 25 V`**; **`C55`, `C60`, `C78` `220 µF / 25 V`**) allows AC rectifier ripple to ride onto the DC supply rails.

#### 2. Cold Start-Up Issue (Weak, Distorted, or Delayed Audio Until Warmed Up)
* **Symptom:** When powered on cold after sitting unplugged, the system produces no audio, weak/scratchy sound, or severe distortion for several minutes until the enclosure warms up, after which it plays normally.
* **Root Cause:** As aging electrolytic capacitors dry out, their Equivalent Series Resistance (ESR) skyrockets when cold and drops slightly as internal ambient heat rises. In the BA750, high cold ESR in the **+5 V regulator input/output filtering (`C74`, `C51`, `C1`)**, the **op-amp virtual-ground bias divider (`C63`, `C64` `1 µF / 50 V`)**, the **mute timing network (`C80` `100 µF / 25 V`)**, or the **DAC/preamp coupling capacitors (`C6`, `C9`, `C18`, `C19`, `C20`, `C73`)** prevents the mute circuit from releasing cleanly or starves the op-amps and DAC of stable bias until warm.

#### 3. Recommended Capacitor Replacement Priority Order
If you are recapping a BA750 / BA735 for hum or cold-start issues, replace the electrolytics in this order of impact:
1. **Tier 1 — Ripple Rejection & Main Power Filter (Fixes Hum Immediately):**
   * **`C33`** (`100 µF / 16 V`) — `U4` Pin 4 (`Ripple_Rejection`) filter *(often found completely open)*
   * **`C59`** (`3300 µF / 25 V`) — Main bridge rectifier bulk filter capacitor
2. **Tier 2 — Secondary Supply Rails, Regulator & Mute Timing (Fixes Cold Start & Rail Noise):**
   * **`CB201`, `CC201`** (`470 µF / 25 V`, marked `C201B` / `C201C`) — Analog rail bulk decoupling
   * **`C55`, `C60`, `C78`** (`220 µF / 25 V`) — Analog rail and `Q4` S/PDIF unlock filter decoupling
   * **`C74`, `C80`** (`100 µF / 25 V`) — `LM78L05` regulator input (`C74`) and `Q3` / `U4` mute timing (`C80`)
   * **`C51`** (`100 µF / 16 V`) & **`C1`** (`10 µF / 16 V`) — +5 V digital rail decoupling for `CS8414` & `CS4334`
3. **Tier 3 — Virtual-Ground Bias, Preamp & Signal Coupling (Restores Clarity & Cold Stability):**
   * **`C63`, `C64`** (`1 µF / 50 V`) & **`C48`** (`1 µF / 50 V`) — `TL084`/`TL082` mid-rail `Vref` filter and subwoofer coupling
   * **`C20`** (`47 µF / 16 V`) & **`C18`, `C19`, `C73`** (`10 µF / 16 V`) — `LM1036M` (`U3`) internal supply and AC bypass caps
   * **`C6`, `C9`** (`3.3 µF / 50 V`) — `CS4334` (`U1`) left/right DAC audio output coupling caps
4. **Tier 4 — Satellite Speaker Output Coupling (If One Satellite Is Weak or Tinny):**
   * **`C30`, `C34`** (`1000 µF / 25 V`) — `TDA1554Q` (`U4` Pins 6 & 8) single-ended satellite output coupling caps

#### 4. No Power / Dead Status LED (`D1`)
* Verify **16.0 V AC** at barrel jack **`J5`** and check continuity across **`FUSE1` (`3.125 A` slow-blow)**.
* Check the four discrete bridge rectifier diodes (**`D2`, `D3`, `D5`, `D7`**) for shorts or open junctions, and verify **~14.9 V DC** across **`C59`**.

#### 5. Stuck in Mute (Power On, No Audio on Any Channel)
* **Mute Control Network:** Measure **`U4` Pin 14 (`Mute`)**. If held low, trace back through **`Q3` (Collector), `C80`, `Q5`, `Q6`, `Q7`**, steering diodes **`D4`, `D6`, `D8`**, and series **39 Ω** resistors **`R4`, `R106`, `R107`**.
* **S/PDIF Lock Detection:** Check **`U2` Pin 28 (`VERF`)** and **`Q4`**. Because the BA750/BA735 has no analog input fallback populated, **`VERF`** goes high whenever no valid coaxial S/PDIF clock is locked on **`J2`**, turning on **`Q4`** and clamping shunt transistors **`Q1`** and **`Q2`** to ground to silence the DAC outputs.

#### 6. High-Volume Hum, Buzz, or Crackling with Modern PCs & External A/D Converters
Modern PCs rarely include native coaxial RCA S/PDIF outputs (which were standard on ~2000-era Sound Blaster / Gateway OEM sound cards), leading users to connect external **Analog-to-Digital (A/D) S/PDIF converters** or **USB-to-S/PDIF bridges** to **`J2`**. Bench testing revealed several failure modes specific to these setups:
* **USB / Switching Power Supply Ground Loops:** Powering an external A/D converter from a PC USB port or a noisy switching wall adapter injects ground-loop hum and switching hash straight across the coaxial shield (`J2` Pin 2) into the BA750 analog ground plane (`Earth`). **Fix:** Power the converter from an isolated linear supply or clean battery bank, or use a coaxial S/PDIF isolation transformer on `J2`.
* **Sample Rate & Stream Format Mismatches (Crackling / Static):** The vintage **`CS8414` (`U2`)** and **`CS4334` (`U1`)** expect standard **16-bit / 44.1 kHz or 48 kHz PCM** stereo streams. Feeding 24-bit / 96–192 kHz streams, compressed Dolby/DTS bitstreams, or unstable clock jitter from inexpensive A/D converters causes intermittent PLL unlock (`VERF` toggling `Q4`) or severe digital crackling. **Fix:** Lock the PC's Windows/macOS audio output format to **16-bit, 44.1 kHz (CD Quality)** or **16-bit, 48 kHz** with all spatial/enhancement DSP disabled.
* **Unshielded / High-Impedance Analog Cables Before the A/D Converter:** Long or unshielded 3.5 mm cables running from a PC's analog line-out into an external A/D converter pick up GPU/CPU coil whine and 60 Hz hum, which the A/D converter digitizes at full scale.

#### 7. Audio Clipping, Harsh Distortion & Overdriving Issues
* **Hot Modern Line-Level Inputs Overdriving `U3` (`LM1036M`):** The `LM1036M` tone/volume stage (`U3`) was designed for vintage ~0.5–1.0 Vrms consumer signal levels (such as a classic Sound Blaster digital/line output). Modern PC DACs and external A/D converters frequently output **2.0 Vrms or higher** at 100% digital volume, which clips the input stage of `U3` even when the satellite volume knob (`J1` Pin 6) is turned down. **Fix:** Keep PC system / digital output volume at **50%–75%** and use the BA750's satellite volume knob for master loudness.
* **Power Rail Headroom Limits (`~14.9 V DC` Single Supply):** Because the `TDA1554Q` (`U4`) runs on an unregulated **~14.9 V DC** single-ended rail, pushing heavy bass boost or high digital input levels quickly drives the bridged subwoofer channel (`Out_3` / `Out_4`) into hard voltage clipping.
* **Subwoofer Trimpot Overdrive (`VR1` 100 kΩ):** If the onboard **`VR1` (`100 kΩ`)** subwoofer level potentiometer is set too high (or has a dirty/intermittent wiper on Pin 2), the summed bass signal from `U5`/`U6` overdrives `U4` Pins 16 & 17, causing muddy, distorted bass while the satellites remain clean.

#### 8. One Satellite Channel Dead or Weak
* Check the **`1000 µF / 25 V`** output coupling capacitors (**`C30`** on `Out_1` and **`C34`** on `Out_2`), ferrite beads (**`F2`**, **`F3`**), and the solder joints on the **9-pin mini-DIN satellite connector (`J1` Pins 4, 7, 8, and 9)**, which frequently crack from cable strain.

---

## 8. Bill of Materials (BOM)

### Integrated Circuits & Regulators

| Reference | Qty | Part / Value | Description |
| :--- | :---: | :--- | :--- |
| **U1** | 1 | **CS4334** | 24-Bit, 96 kHz Stereo D/A Converter (SOIC-8) |
| **U2** | 1 | **CS8414** | 96 kHz Digital Audio Interface Receiver (SOIC-28) |
| **U3** | 1 | **LM1036M** | Dual DC-Operated Tone/Volume/Balance IC |
| **U4** | 1 | **TDA1554Q** | 2 × 22 W BTL / 4 × 11 W Single-Ended Power Amplifier |
| **U5** | 1 | **TL084** | Quad JFET-Input Operational Amplifier |
| **U6** | 1 | **TL082** | Dual JFET-Input Operational Amplifier |
| **U7** | 1 | **LM78L05ACZ** | +5 V Positive Voltage Regulator |

### Transistors & Diodes

| Reference | Qty | Part / Value | Description / Marking |
| :--- | :---: | :--- | :--- |
| **Q1, Q2, Q3, Q4, Q6** | 5 | **MMBT3904** | Small-Signal NPN Transistor, SOT-23 (SMD: `1AM`) |
| **Q5, Q7** | 2 | **MMBT3906** | Small-Signal PNP Transistor, SOT-23 (SMD: `2AT`) |
| **D1** | 1 | **LED** | Power / Status Light Emitting Diode |
| **D2, D3, D5, D7** | 4 | **Bridge Diode** | Discrete Full-Wave Bridge Rectifier Diodes |
| **D4, D6, D8** | 3 | **Small-Signal Diode** | Switching / Control Diodes |

### Capacitors (Polarized / Electrolytic)

| Reference | Qty | Value / Rating | Notes / Silkscreen Marking |
| :--- | :---: | :--- | :--- |
| **C59** | 1 | **3300 µF / 25 V** | Main bulk power supply filter capacitor |
| **C30, C34** | 2 | **1000 µF / 25 V** | Satellite output AC-coupling capacitors |
| **CB201, CC201** | 2 | **470 µF / 25 V** | Marked `C201B` and `C201C` on PCB silkscreen |
| **C55, C60, C78** | 3 | **220 µF / 25 V** | Power rail decoupling capacitors |
| **C33, C51** | 2 | **100 µF / 16 V** | Marked `100 16S 9P0` |
| **C74, C80** | 2 | **100 µF / 25 V** | Electrolytic decoupling capacitors |
| **C20** | 1 | **47 µF / 16 V** | Marked `47 16S 9ED` |
| **C1** | 1 | **10 µF / 16 V** | Electrolytic capacitor |
| **C18, C19, C73** | 3 | **10 µF / 16 V** | Marked `10 16S 910` |
| **C6, C9** | 2 | **3.3 µF / 50 V** | Electrolytic capacitors |
| **C48** | 1 | **1 µF / 50 V** | Marked `1 uF 50S 9KD` |
| **C63, C64** | 2 | **1 µF / 50 V** | Electrolytic capacitors |

### Capacitors (Unpolarized / Ceramic & Film)

| Reference | Qty | Value | Notes |
| :--- | :---: | :--- | :--- |
| **C2–C5, C7, C8, C10–C17, C21–C23, C26, C27, C29, C31, C32, C35–C37, C40–C47, C49, C50, C52–C54, C56, C58, C61, C62, C65–C72, C75, C76, C79, C998, C999** | 55 | **Unmarked** | SMD ceramic bypass, decoupling, and filter capacitors |

### Resistors & Potentiometers

| Reference | Qty | Value | Notes / SMD Marking |
| :--- | :---: | :--- | :--- |
| **R101, R102, R103, R104, R105** | 5 | **0 Ω** | Zero-ohm jumper resistors |
| **R46, R51, R76, R83** | 4 | **27 Ω** | Zobel / output network resistors |
| **R4, R106, R107** | 3 | **39 Ω** | Mute / supply series resistors |
| **R13, R14** | 2 | **115 Ω** | LED current-limiting resistors |
| **R47** | 1 | **150 Ω (3 W)** | High-wattage regulator drop resistor |
| **R85** | 1 | **180 Ω** | — |
| **R75** | 1 | **200 Ω** | — |
| **R53, R54, R62, R63, R64, R65** | 6 | **330 Ω** | — |
| **R3** | 1 | **470 Ω** | CS8414 PLL loop filter (`FILT`) |
| **R77, R79, R84** | 3 | **1.0 kΩ** | — |
| **R26, R42** | 2 | **1.43 kΩ** | — |
| **R44** | 1 | **1.998 kΩ (1998 Ω)** | Precision filter resistor |
| **R60, R70** | 2 | **2.0 kΩ** | — |
| **R45** | 1 | **2.90 kΩ (2900 Ω)** | Precision filter resistor |
| **R74** | 1 | **3.0 kΩ** | — |
| **R71, R73, R81** | 3 | **3.9 kΩ** | — |
| **R78** | 1 | **4.99 kΩ** | — |
| **R50** | 1 | **5.90 kΩ** | — |
| **R27** | 1 | **8.66 kΩ** | Marked `8661` |
| **R1, R2, R5, R6, R7, R8, R80** | 7 | **10 kΩ** | — |
| **R21, R24** | 2 | **11.5 kΩ** | — |
| **R48, R49, R82** | 3 | **20 kΩ** | — |
| **R10, R41** | 2 | **24 kΩ** | — |
| **R25, R43** | 2 | **28.0 kΩ** | — |
| **R52** | 1 | **29.4 kΩ** | — |
| **R72** | 1 | **33 kΩ** | — |
| **R61** | 1 | **39 kΩ** | — |
| **R33, R34, R35, R40, R903** | 5 | **47 kΩ** | `R903` silkscreen hidden on PCB |
| **R22, R23, R38, R39** | 4 | **56.2 kΩ** | — |
| **R66, R67** | 2 | **64.9 kΩ** | — |
| **R15, R32, R57, R59** | 4 | **75 kΩ** | — |
| **R55** | 1 | **154 kΩ** | — |
| **R68, R69** | 2 | **267 kΩ** | — |
| **VR1** | 1 | **100 kΩ** | 3-Terminal Subwoofer Level Potentiometer (`R_Potentiometer`) |

### Inductors, Fuse & Connectors

| Reference | Qty | Value / Part | Description |
| :--- | :---: | :--- | :--- |
| **F1–F7** | 7 | **Ferrite Bead** | EMI/RF suppression ferrite beads |
| **FUSE1** | 1 | **3.125 A SB Fuse** | Slow-blow AC input fuse (Marked `FUSE` on PCB) |
| **J1** | 1 | **Satellite 9-Pin** | 9-pin system / satellite speaker & control connector |
| **J2** | 1 | **Coaxial RCA Jack** | S/PDIF digital coaxial audio input |
| **J3** | 1 | **Sub Woofer +** | Positive internal subwoofer terminal |
| **J4** | 1 | **Sub Woofer -** | Negative internal subwoofer terminal |
| **J5** | 1 | **Barrel Jack (16 VAC)** | AC power input barrel connector |

---

## 9. KiCad ERC Notes (Rev R16)
* **Net Count:** `139` verified electrical nets (merging `Q3` Collector / `C80` with `U4` Pin 14 `Mute`, and updating `VR1` to a 3-terminal `Device:R_Potentiometer` symbol).
* **Expected Benign ERC Messages:** All `5` remaining ERC errors (`power_pin_not_driven` on passive-output custom symbols `U7`/`D2`/`D3`, and `U2` Pin 17 tied to Pin 18 for hardware mode strapping) and `139` warnings (`BA735` local symbol library cache) are benign symbol-metadata artifacts and do not affect electrical connectivity.
