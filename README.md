# LW6 Work 8: Figure 4 (CE Amplifier + Emitter Follower) AI Circuit Design

An interactive web application for **Lab Work 6 / Work 8** in *Advanced Electrical and Electronics Engineering*.  
This project uses the **same circuit topology as Figure 4 (Section 4.4: Cascaded Common-Emitter Amplifier + Emitter Follower)** and optimizes its resistor values to standard E12 components for lower output impedance and stronger heavy-load driving capability.

## Redesigned Component Values (Figure 4 Topology)

| Component | Original Lab 6 (Figure 4) | AI-Redesigned Value | Purpose of Change |
|---|---:|---:|---|
| $R_1$ (CE Bias) | $47\text{ k}\Omega$ | **$33\text{ k}\Omega$** | Stiffer base bias divider |
| $R_2$ (CE Bias) | $22\text{ k}\Omega$ | **$15\text{ k}\Omega$** | Maintains $V_{B1} \approx 1.88\text{ V}$ |
| $R_C$ (CE Collector) | $2.2\text{ k}\Omega$ | **$1.5\text{ k}\Omega$** | Reduces source resistance driving Q2 |
| $R_{E1}$ (CE Emitter) | $1\text{ k}\Omega$ | **$680\ \Omega$** | Increases $I_{E1}$ to $1.73\text{ mA}$ (lower $r'_{e1}$) |
| $R_{E2}$ (EF Emitter) | $1\text{ k}\Omega$ | **$470\ \Omega$** | Increases $I_{E2}$ to $5.76\text{ mA}$ (lower $z_{out}$) |
| $V_{CC}, C_1, C_E, C_o$, Attenuator | $6\text{ V}, 10\ \mu\text{F}, 470\ \mu\text{F}, 470\ \mu\text{F}, 22\text{ k}\Omega/100\ \Omega$ | **Unchanged** | Same topology & measurement setup |

## Theoretical Performance Summary (Student ID `**11`, $\beta = 300$)

- Input Signal: $v_s = 1010\text{ mV}_{\text{pp}}$, $v_{in} = v_s / 221 = 4.570\text{ mV}_{\text{pp}}$
- Output Impedance: $z_{out} = \mathbf{9.32\ \Omega}$ (improved from $16.92\ \Omega$)
- Input Impedance (at $C_1$): $z_{in} = \mathbf{3.14\text{ k}\Omega}$
- Cascaded Gain $A_V$: **$89.36\times$** ($100\ \Omega$), **$96.78\times$** ($1\text{ k}\Omega$), **$97.60\times$** ($10\text{ k}\Omega$)
- Total Supply Current: **$7.62\text{ mA}$** (safely under the $50\text{ mA}$ limit)

## Quick Start

See [INSTALL.md](./INSTALL.md) for local usage and GitHub Pages deployment instructions.
