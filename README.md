# 🔊 Single-Supply Audio Amplifier (LM741 & BC547)

A simple, portable **single-supply audio amplifier circuit** built using an **LM741 Operational Amplifier** and a **BC547 NPN Transistor**. This project amplifies weak audio signals from a smartphone or laptop audio jack to drive an external speaker using a single 9V DC battery.

---

##  Project Overview

While the LM741 op-amp is traditionally designed for dual-supply ($+V$ and $-V$) operation, this circuit uses a **virtual ground biasing network (4.5V)** so it can run smoothly from a single 9V battery. The LM741 acts as a voltage follower (buffer) for impedance matching, and the BC547 transistor serves as a Class-A output driver stage to deliver sufficient current to the speaker.



##  Circuit Diagram

![Audio Amplifier Circuit Diagram](circuit_diagram.png)




##  Components Used

| Component | Designator | Specification / Value | Quantity |
| :--- | :---: | :--- | :---: |
| Operational Amplifier | U1 | LM741 | 1 |
| NPN Transistor | Q1 | BC547 | 1 |
| Speaker | LS1 | 8Ω / 4Ω (Small) | 1 |
| Audio Jack | J1 | 3.5mm Audio Jack (AudioJack2) | 1 |
| Resistors | R1, R2 | 1 kΩ | 2 |
| Resistor | R3 | 47 kΩ | 1 |
| Resistor | R4 | 22 kΩ | 1 |
| Capacitor | C1 | 1 µF (Electrolytic) | 1 |
| Capacitor | C2 | 10 µF (Electrolytic) | 1 |
| Capacitor | C4 | 100 µF (Electrolytic) | 1 |
| Power Supply | — | 9V DC Battery | 1 |

---

##  Working Principle

The circuit operates across four main stages:

### 1. Audio Input Stage (`J1`, `C1`)
* **J1 (AudioJack2):** Receives the weak AC audio signal (`Signal`) and ground (`GND`) from the audio source.
* **C1 (1 µF Coupling Capacitor):** Allows the AC audio signal to pass into the op-amp while blocking any unwanted DC offset, protecting both the audio source and the amplifier's biasing.

### 2. Virtual Ground & Biasing Stage (`R1`, `R2`, `C2`, `R3`)
Since a single 9V battery is used instead of a dual power supply, a mid-supply reference voltage (**4.5V**) is created so both positive and negative half-cycles of the audio signal can swing without clipping:
* **R1 & R2 (1 kΩ each):** Form a voltage divider that splits the 9V supply into **4.5V**.
* **C2 (10 µF Decoupling Capacitor):** Filters out AC ripple and noise, keeping the 4.5V virtual ground stable.
* **R3 (47 kΩ):** Feeds the 4.5V DC bias voltage to the non-inverting input (Pin 3) of the LM741.

### 3. Buffer / Pre-Amplifier Stage (`U1 - LM741`)
* The output (Pin 6) is directly connected to the inverting input (Pin 2), configuring the LM741 as a **Voltage Follower (Buffer)** with unity gain ($A_v = 1$).
* It provides **high input impedance** and **low output impedance**, drawing minimal current from the audio source while cleanly driving the next stage.

### 4. Coupling & Output Driver Stage (`C4`, `R4`, `Q1`, `LS1`)
* **C4 (100 µF):** Blocks the 4.5V DC component from the LM741 output and passes only the pure AC audio signal to the base of the BC547 transistor.
* **R4 (22 kΩ) & Q1 (BC547):** `R4` supplies bias current from the collector side to turn on the transistor. Because the LM741 alone cannot supply enough current for a speaker, the **BC547** operates as a **Class-A common-emitter amplifier** to boost the signal power.
* **LS1 (Speaker):** Connected to the collector of Q1. Varying audio current modulates the current through the speaker coil, vibrating the diaphragm to produce sound.

---

##  Signal Flow

```text
Audio Jack (J1) ──► C1 (DC Block) ──► LM741 (Buffer) ──► C4 (DC Block) ──► BC547 (Amplifier) ──► Speaker (LS1)
