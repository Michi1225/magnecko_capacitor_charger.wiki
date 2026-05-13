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

# Preliminary Design Calculations

According to initial PLECS simulations, a switching frequency of approximately 500 kHz appears reasonable.

While this is still a relatively high switching frequency, the primary-side switches only experience approximately 50 V switching stress, and the ZVS operation should significantly reduce EMI compared to the current hard-switched buck-boost implementation.

The preliminary design results in:
- Output filter inductance: 100 µH
- Output inductor saturation current: 1.5 A
- Transformer turns ratio: 1:5
- Transformer volt-second product: 25 Vµs

---

## Transformer Design

For the transformer, an EELP18 core appears suitable.

A winding ratio of 4:20 can be used, while the secondary winding may be implemented on a separate PCB to simplify routing and improve manufacturability.

---

## Output Filter Inductor

