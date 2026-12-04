# 180nm CMOS Single-Stage OTA & Unity-Gain Buffer

Transistor-level design, small-signal verification, and closed-loop feedback analysis of a **Single-Stage Operational Transconductance Amplifier (SSOTA)** in a **180 nm CMOS** process ($V_{DD} = 1.8\text{ V}$), simulated using **Cadence Virtuoso** and **Spectre**.

The project progresses from foundational 180 nm NMOS/PMOS device characterization and CMOS inverter dynamics to the first-principles synthesis of a 5-transistor differential-pair OTA driving a $10\text{ pF}$ capacitive load, benchmarked in a unity-gain buffer configuration against an ideal VCVS macro-model.

---

## Key Performance Summary (SSOTA)

| Parameter | Target Specification | Theoretical | Simulated (Spectre) |
| :--- | :---: | :---: | :---: |
| **Supply Voltage ($V_{DD}$)** | $1.8\text{ V}$ | $1.8\text{ V}$ | $1.8\text{ V}$ |
| **Load Capacitance ($C_L$)** | $10\text{ pF}$ | $10\text{ pF}$ | $10\text{ pF}$ |
| **Slew Rate (SR)** | $10\text{ V}/\mu\text{s}$ | $10\text{ V}/\mu\text{s}$ | $10.03\text{ V}/\mu\text{s}$ |
| **Tail Current ($I_{SS}$)** | — | $100\,\mu\text{A}$ | $100.32\,\mu\text{A}$ |
| **Input Transconductance ($g_{m1,2}$)** | — | $628.32\,\mu\text{S}$ | $635.07\,\mu\text{S}$ |
| **Output Resistance ($R_{out}$)** | — | $66.67\text{ k}\Omega$ | $183.75\text{ k}\Omega$ |
| **Open-Loop DC Gain ($A_{Vdm}$)** | Maximize | $32.4\text{ dB}$ ($41.9\text{ V/V}$) | **$41.34\text{ dB}$ ($116.6\text{ V/V}$)** |
| **Open-Loop $-3\text{ dB}$ Bandwidth** | — | — | **$79.43\text{ kHz}$** |
| **Gain-Bandwidth Product (GBP)** | $10\text{ MHz}$ | $10\text{ MHz}$ | **$\approx 10.0\text{ MHz}$** |
| **Input Common-Mode Range (ICMR)** | $0.8\text{ V} - 1.6\text{ V}$ | $0.8\text{ V} - 1.6\text{ V}$ | Verified ($V_{CM} = 1.2\text{ V}$) |

> *Note: Simulated $R_{out}$ ($1/(g_{ds,n} + g_{ds,p})$ with $g_{ds,n} = 3.22\,\mu\text{S}$ and $g_{ds,p} = 2.22\,\mu\text{S}$) exceeds the hand-calculated estimate because the $L = 1\,\mu\text{m}$ BSIM3/4 model exhibits lower channel-length modulation than the conservative $\lambda_n = 0.1\text{ V}^{-1}, \lambda_p = 0.2\text{ V}^{-1}$ hand-calculation parameters, yielding higher open-loop gain ($41.34\text{ dB}$).*

---

## Transistor Sizing ($L = 1\,\mu\text{m}$ across all devices)

Channel length was set to $L = 1\,\mu\text{m}$ to suppress short-channel effects and maximize intrinsic output impedance ($r_o$).

| Transistor(s) | Role | Type | Width ($W$) | Length ($L$) | Quiescent $I_D$ |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **$M_1, M_2$** | Differential Input Pair | NMOS | $14.6\,\mu\text{m}$ | $1.0\,\mu\text{m}$ | $50.23\,\mu\text{A}$ |
| **$M_3, M_4$** | Active Current-Mirror Load | PMOS | $26.7\,\mu\text{m}$ | $1.0\,\mu\text{m}$ | $50.18\,\mu\text{A}$ |
| **$M_5, M_6$** | Tail Current Sink & Bias Mirror | NMOS | $37.3\,\mu\text{m}$ | $1.0\,\mu\text{m}$ | $100.32\,\mu\text{A}$ |

---

## Circuit Design & Simulation Results

### 1. SSOTA DC Operating Point & Small-Signal Verification
All transistors are biased solidly in saturation with symmetric branch currents ($I_{D1} = I_{D2} \approx 50.2\,\mu\text{A}$) and $g_{m1,2} = 635.07\,\mu\text{S}$, closely matching the $628.32\,\mu\text{S}$ target required for a $10\text{ MHz}$ GBP across $C_L = 10\text{ pF}$.

![SSOTA DC Annotated Schematic](images/ssota_dc_annotated.png)

---

### 2. Open-Loop AC Frequency Response
A $1\text{ V}$ AC sweep confirms a low-frequency differential gain of **$41.34\text{ dB}$**, a dominant output pole at **$79.43\text{ kHz}$**, a clean $-20\text{ dB/dec}$ roll-off, and a **$10\text{ MHz}$** unity-gain crossover.

![SSOTA Open-Loop AC Bode Plot](images/ssota_ac_bode.png)

---

### 3. Open-Loop Transient Linearity vs. Closed-Loop Unity-Gain Buffer
In open-loop operation, pushing a $1\text{ kHz}$ sinusoidal input into the millivolt regime drives the output transistors out of saturation, causing severe gain compression and harmonic distortion:

![Open-Loop Large-Signal Clipping](images/ssota_openloop_clipping.png)

Configuring the SSOTA in a **100% negative feedback ($\beta = 1$) unity-gain buffer** reduces the differential input error voltage to $v_{id} = V_{in}/(1 + A_0)$ and extends the $-3\text{ dB}$ bandwidth directly to the $10\text{ MHz}$ GBP limit:

| Buffer Metric | Ideal VCVS Macro-Model ($A_0 = 116.37, R_o = 183.2\text{ k}\Omega$) | Practical Transistor-Level SSOTA Buffer |
| :--- | :---: | :---: |
| **Low-Frequency Gain ($1\text{ Hz}$)** | $-74.32\text{ mdB}$ | $-78.67\text{ mdB}$ |
| **Closed-Loop $-3\text{ dB}$ Bandwidth** | $10.0\text{ MHz}$ ($-3.00\text{ dB}$) | $10.0\text{ MHz}$ ($-2.94\text{ dB}$) |
| **Transient Tracking ($10\text{ mV} - 100\text{ mV}$, $1\text{ kHz}$)** | Linear, undistorted | Linear, distortion-free |

![Practical Unity-Gain Buffer Schematic](images/buffer_practical_schematic.png)
![Practical Buffer AC Response](images/buffer_ac_comparison.png)
![Practical Buffer 100mV Transient Tracking](images/buffer_transient_100mv.png)

---

## Foundational Characterization (180 nm Node)

Prior to OTA synthesis, baseline device physics and static/dynamic CMOS switching were verified:
* **NMOS & PMOS Characterization ($W = 50\,\mu\text{m}, L = 1\,\mu\text{m}$):** Extracted $I_D$–$V_{DS}$ output families, $g_m$ vs. $I_D$ ($0–500\,\mu\text{A}$) square-law scaling, and diode-connected ($V_{GS} = V_{DS}$) active-load characteristics.
* **CMOS Inverter ($W_p = 10\,\mu\text{m}, W_n = 4\,\mu\text{m}, L = 1\,\mu\text{m}, C_L = 0.1\text{ pF}$):** Verified symmetric $V_M \approx V_{DD}/2$ VTC switching threshold and $10\text{ kHz}$ transient rail-to-rail inversion.

<details>
<summary>View Foundational Plots (NMOS I-V & CMOS Inverter VTC)</summary>

![NMOS Output Characteristics](images/mosfet_nmos_iv.png)
![CMOS Inverter VTC](images/inverter_vtc.png)

</details>

---

## Documentation
The complete theoretical derivations, DC/AC/transient testbenches, and full Cadence waveform logs are available in [`docs/EE301_Analog_Circuits_Report.pdf`](docs/EE301_Analog_Circuits_Report.pdf).

## Tools Used
* **Cadence Virtuoso** (Schematic Editor L, ADE L, ViVA XL)
* **Spectre** Circuit Simulator (180 nm CMOS PDK)
