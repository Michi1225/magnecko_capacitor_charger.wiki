# Capacitor Charger Topology Evaluation

## Motivation

While testing Revision 2 of the capacitor charger, which implements an inverting buck-boost topology, several drawbacks became apparent that are intrinsic to the topology itself.

Most importantly, any topology with boost behavior exhibits a right-half-plane (RHP) zero in its transfer function. This significantly complicates control, especially at large duty cycles, where small duty-cycle changes result in disproportionately large gain changes. As a consequence, the system becomes difficult to stabilize and highly sensitive to disturbances and parameter variations.

Additionally, the buck-boost topology requires hard switching at voltages of up to 250 V. Combined with a switching frequency of 1 MHz and fast GaN switches, this results in severe electromagnetic interference (EMI). During testing, the EMI became strong enough that connecting the ST-Link debugger to the PCB caused one of the connected monitors to temporarily shut down during the charging process.

Furthermore, the topology is non-isolated, which raises concerns regarding the protection of the robot electronics and overall system safety.

---

## Goal

The goal is to replace the current topology with a converter that naturally achieves soft-switching behavior without significantly increasing control complexity.

The new charger must still satisfy the original system requirements:

- Charge a 1 mF output capacitor
- Reach 200 V output voltage
- Complete charging within 200 ms

However, it is unlikely that all of these requirements can be achieved simultaneously without increasing the overall converter volume.

---

# Topology Investigation

Three isolated converter topologies were investigated, with particular focus on minimizing magnetic component size and overall converter volume:

1. Series Resonant Converter (SRC)
2. Quasi-Resonant Flyback Converter (QRFB)
3. Phase-Shifted Full-Bridge Converter (PSFB)

---

## Series Resonant Converter (SRC)

As a resonant topology, the SRC naturally achieves zero-voltage switching (ZVS), or at least low-voltage switching, due to the sinusoidal resonant tank current and voltage waveforms. This significantly reduces switching losses and EMI generation.

Another advantage is the relatively simple control approach. By measuring a Quasi-Peak value of the resonant tank current, it is possible to control the primary side to a constant amplitude.

However, resonant converters inherently exhibit substantial circulating reactive energy within the resonant tank. A significant portion of the resonant current therefore does not contribute to useful output power transfer.

As a consequence, the ratio between:
- resonant inductor peak current (which largely determines magnetic core size), and
- transferred output power

is relatively poor. This results in comparatively large magnetic components.

---

## Quasi-Resonant Flyback Converter (QRFB)

The quasi-resonant flyback converter proved to be the least promising option.

To achieve ZVS or low-voltage switching, the transformer stray inductance and switch-node capacitance must be carefully matched. Achieving this reliably is difficult in practice and strongly dependent on parasitic parameters.

Additionally, the QRFB suffers from a drawback similar to the SRC: relatively high peak currents compared to the transferred output power. Since the converter operates primarily in discontinuous conduction mode (DCM), the peak magnetizing current becomes large for the required energy transfer.

This again increases magnetic component size and current stress.

---

## Phase-Shifted Full-Bridge Converter (PSFB)

The PSFB appears to be the most promising topology.

It naturally achieves ZVS through the transformer leakage inductance (or a small additional series inductance) without requiring a resonant tank specifically dedicated to soft switching. Unlike the SRC, most circulating current directly contributes to output power transfer.

Furthermore, the converter operates in continuous conduction mode (CCM), which significantly improves the ratio between:
- peak current, and
- transferred average power.

This allows for smaller magnetic components while still maintaining soft-switching operation and reduced EMI generation.

---

# Implementation Details

According to initial PLECS simulations, a switching frequency of approximately 500 kHz appears reasonable.

While this is still a relatively high switching frequency, the primary-side switches only experience approximately 50 V switching stress, and the ZVS operation should significantly reduce EMI compared to the current hard-switched buck-boost implementation.

The preliminary design results in:
- Output filter inductance: 100 µH
- Output inductor saturation current: 1.5 A
- Transformer turns ratio: 1:5
- Transformer volt-second product: 25 Vµs
- Primary Commutation Inductance: 100nH

---
## MOSFET Selection
When selecting the primary full bridge MOSFETs, the main focus lies in decreasing the effective output capacitance $C_{OSS}$, while maintaining sufficiently large breakdown voltage of at least 80V, and a relatively small $R_{DS,on}$. Minimizing the effective output capacitance allows for smaller commutation inductance while still ensuring ZVS, since the commutation inductance must provide enough energy to discharge and charge the output capacitance according to:\
\
$$\tfrac{1}{2}L_cI_{pk}^2 = \tfrac{1}{2}(2C_{OSS})V_{in}^2$$\
\
For this application, the [IAUZ20N08S5L300](https://www.infineon.com/assets/row/public/documents/10/49/infineon-iauz20n08s5l300-datasheet-en.pdf?fileId=5546d4626f1cf1c5016f1e6316a2012e) was used, with a $C_{OSS}$ of approximately 80pF at 50V, a Breakdown voltage of 80V and an on-state resistance of 30mΩ.

## Commutation Inductance Design
To avoid the need to design the Transformer for a specific leakage inductance, an external commutation inductor of approximately 100nH is added, which ensures the ZVS operation of the Converter. As seen in simulations, larger commutation inductance increases the transformers Voltage-Time product, and also decreases the maximal effective duty cycle by increasing the required dead time. Thus, we would like to minimize the needed commutation Inductance.\
With the chosen Inductance and MOSFETs, the required peak current to ensure ZVS is:\
\
$$I_{pk} = \sqrt{\dfrac{2C_{OSS}V_{in,max}^2}{L_c}} = 2A$$\
A current of 2A, should always be guaranteed in normal operation. According to simulations, the peak primary current is <10A. For this, a commercial product such as the [6-2176797-0](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1773151-4&DocType=Data%20Sheet&DocLang=English&DocFormat=pdf&PartCntxt=6-2176797-0) could be used. 
## Transformer Design
The required turns ratio can be calculated in the following way:\
\
$$\dfrac{N_P}{N_S} =\dfrac{V_{in,min}}{V_{out,max}} = \dfrac{40V}{200V} = 1:5$$
\
\
Even though one should account for losses, a 1:5 ratio will suffice, since the input voltage should never reach as low as 40V.
According to simulations performed in PLECS, the peak primary side flux linkage is $\Psi_{max} = 25V\mu s$. To keep the transformer core from saturating, the core magnetic field density should stay below $B_{max} = 250mT$. With this we get an Area-Turns product of:\
\
$$N\cdot A = \dfrac{\Psi_{max}}{B_{max}} = \dfrac{25V\mu s}{250mT} = 100Tmm^2$$
\
\
To achieve this, we can use the [RM6 LP core by TDK](https://www.tdk-electronics.tdk.com/inf/80/db/fer/rm_6.pdf) with 4 primary and 20 secondary windings. The windings are distributed on four 0.6mm PCBs with 4.5oz/ft^2 (or $\sim 157\mu m$) with the following stackup:\
\
<img width="952" height="782" alt="image" src="https://github.com/user-attachments/assets/914ddcd1-b8ce-441a-ab0e-a83110cd01e2" />
\
The main PCB has no copper, and is only used as a mechanical mount. The primary and secondary Windings are interleaved, in order to improve proximity effects, while keeping inter-winding capacitances at a moderate level.


## Output Filter Inductor
The output filter is sized according to simulations performed in PLECS. To minimize the size of the output inductor, an off-the-shelve Inductor is used, such as the [HCM1A0805V3-101-R](https://www.eaton.com/content/dam/eaton/products/electronic-components/resources/data-sheet/eaton-hcm1a0805v3-automotive-power-inductor-data-sheet-elx1485-en.pdf).

## Full-Bridge Rectifier
For the rectifier, a full bridge rectifier is chosen, to simplify transformer design, by avoiding the need for a center tap. To avoid reverse recovery effects, which would worsen EMI performance of the converter, no synchronous rectifier is used. Instead, SiC-Schottky diodes are used. While this will generate more losses, the improved EMI performance certainly is worth it.

## Current measurement

Since the controller will regulate to a constant output current, the output current has to be known. For this, either the Output inductor current can be measured directly or it can be inferred by measuring the reflected current on the primary.
Measuring the current directly on the secondary side is the easier method, since no special attention needs to be taken on the exact moment when sampling is performed, while sampling on the primary side needs to be carefully timed, in order not to measure an incorrect current (e.g. magnetization current). However, measuring on the secondary will require a dedicated isolated secondary side supply, which will require more space. To get a fast overcurrent protection (OCP), the current on the primary side can still be measured directly, if only for the OCP.
For the current measurement on the secondary side, a ∆Σ-Modulator could be used. This would have the advantage of better noise immunity, while providing isolation. However, exact timed sampling would not be possible anymore.

### Implementation
As described above, two seperate current measurements are performed, one on the primary and one on the secondary side. On the primary side an [INA241](https://www.ti.com/lit/ds/symlink/ina241a-q1.pdf?ts=1779093913659&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct-category%252Famplifiers%252Fcurrent-sense%252Fanalog%252Fproducts.html) , a fast current sense amplifier, was used. The while it would in theory be possible to reconstruct the secondary side current (needed for current control) from the primary side current, a very high sensor bandwidth and exactly timed ADC sampling only inside the active power transfer window would be needed in order to avoid reconstruction errors. Thus, the primary side current measurement is primarily used for over-current protection (OCP). The total theoretic maximum propagation delay from overcurrent to FET turn-off would be:\
\
$$t_{pd,max} = t_{INA} + t_{pd,COMP} + t_{pd, NAND} + t_{pd,LATCH} + t_{pd, AND} + t_{pd,GD} = 1\mu s + 40ns + 3.8ns + 4.3ns + 5.6ns + 115ns = 1.2\mu s$$ \
\
The secondary side current measurement is used for the controller. It is implemented using a ∆Σ modulator, specifically, the [AMC0106M05](https://www.ti.com/lit/ds/symlink/amc0106m05.pdf?ts=1780289123784&ref_url=https%253A%252F%252Fwww.google.com%252F) was used. With an external clock of 20MHz, a $sinc^3$ filter, and an Oversampling ration of 256, we can achieve a resolution of 16bit at a sampling frequency of 78kSPS.

## Voltage measurement

The secondary side voltage measurement is also implemented using a ∆Σ modulator. For this, the [AMC0136](https://www.ti.com/lit/ds/symlink/amc0136.pdf?ts=1784109915407&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct-category%252Fisolation%252Fisolated-adcs%252Fproducts.html) was used, with the same configuration as the secondary side current measurement.

## Safety Considerations

As the involved voltages and energies can potentially be fatal, the design must implement some safety measures. To avoid any exposed potentially harmful pads, the whole PCB will be coated in conformal coating. This will prevent a person to touch any high voltage components.
As this capacitor charger is meant for use in Magnecko's lower leg, and the HV leads will connect to the EPM controller on the foot via spring loaded pins, a safety mechanism had to be implemented to avoid exposing HV on the spring loaded pins, when no foot is connected. This specific implementation uses a Timeout Watchdog Timer, specifically the [TPS3435](https://www.ti.com/lit/ds/symlink/tps3435.pdf?ts=1784067724506) with a 20ms timeout. The triggering signal is fed through the spring loaded pins and then back again, such that if the foot is disconnected, the WD output is asserted, and the capacitors are discharged to below 60V within 2.5 seconds.

---
# Control Scheme
As this application is designed to charge only an output capacitor as quickly as possible, a constant current controller is used, that regulates the output inductor current to a constant value. Three different control schemes were evaluated.

## Naïve Implementation
The first control scheme is a naïve constant current regulator. The equivalent circuit is the following:
\

<img width="480" height="277" alt="image" src="https://github.com/user-attachments/assets/501ddb3d-b0ba-4788-9666-deeee2255158" />

we get the following circuit equations:\
\
$$L\dfrac{di_L}{dt} = V_{in} - i_L\cdot R - v_{out}$$\
$$v_{out} = \dfrac{1}{C}\int_0^t i_L dt$$\
Applying the Laplace transform to these equations and regrouping, we get:\
\
$$(sL + R) i_L = V_{in} - v_{out}$$\
$$v_{out} = \dfrac{1}{sC} i_L$$\
$$\Rightarrow i_L = V_{in}\dfrac{1}{R + sL + \tfrac{1}{sC}}$$

With $V_{in} = \dfrac{V_{DC} \cdot n}{\pi}\varPhi$, we get the resulting transferfunction from $\varPhi$ to $i_L$\
\
$$G_{i\varPhi} = \dfrac{V_{DC} \cdot n}{\pi}\dfrac{sC}{1 + sCR + s^2LC}$$
\
The proposed naïve implementation is a PI controller on the current, with 
\
$$G_{PI} = K_P(1 + \tfrac{\omega_z}{s})$$
\
and the resulting constrol scheme\
<img width="566" height="129" alt="image" src="https://github.com/user-attachments/assets/0245e6b8-d77d-4a44-8dec-e028822b877a" />

The resulting closed loop system response can be seen below. It is obvious, that a simple PI controller is unable to track this second order system.\
<img width="1940" height="1938" alt="bode_step_response" src="https://github.com/user-attachments/assets/b9b246fa-333f-4acb-8d2f-24a4f3467a07" />

## Output Voltage Compensated Current Controller
In order to track the current reference properly, the system needs to be reduced to a first order system. This can be done by feed-forwarding the output voltage. The resulting equivalent circuit is the following:
\
<img width="490" height="277" alt="image" src="https://github.com/user-attachments/assets/fe199023-4d71-49e8-a70e-131c8e69918d" />
\
We again get the circuit equation for the inductor current, but the output voltage is a measured value:
\
$$L\dfrac{di_L}{dt} = V_{in} - i_L\cdot R - v_{out}$$
\
Thus, by setting $V_{in} = V_{in}' + v_{out}$, thus feed-forwarding $v_{out}$, we simplify the system dynamics to:
\
$$(sL + R) i_L = V_{in}'$$
\
where $V_{in}'$ is the PI output. The resulting phase shift is then:
\
$$\varPhi = \dfrac{\pi}{V_{DC}\cdot n}(V_{in}' + v_{out})$$
\
Assuming fairly slow system dynamics ($\hat v_{out} \approx 0$), we get the following transfer function:
\
$$G_{i v_{in}'} = \dfrac{V_{DC}\cdot n}{\pi}\dfrac{1}{R + sL}$$\
$$G_{PI} = K_P(1+\tfrac{\omega_z}{s})$$\
$$\Rightarrow G_{cl} =\dfrac{G_{i v_{in}'}G_{PI}}{1 + G_{i v_{in}'}G_{PI}} = \tfrac{}{}$$\

<img width="871" height="305" alt="image" src="https://github.com/user-attachments/assets/d9f1f6c1-4b48-447b-8dab-1ff5e0cb1d6d" />

## Testing
### Voltage measurement
With the chosen configuration, 