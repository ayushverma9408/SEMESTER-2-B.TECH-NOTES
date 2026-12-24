# Lesson 26 — BJT DC Analysis and MOSFET Fundamentals

## Part A — Basic BJT DC analysis

### 1. Fixed-bias NPN circuit

Consider an NPN transistor with emitter grounded, a base resistor $R_B$ connected to $V_{CC}$, and a collector resistor $R_C$ connected to $V_{CC}$.

For a silicon transistor in a simple active-region approximation:

$$V_{BE}\approx0.7\text{ V}$$

Base current:

$$\boxed{I_B=\frac{V_{CC}-V_{BE}}{R_B}}$$

Assuming active operation:

$$I_C=\beta I_B$$

Collector-emitter voltage:

$$\boxed{V_{CE}=V_{CC}-I_CR_C}$$

### Example 1

Given $V_{CC}=10$ V, $R_B=470$ kΩ, $R_C=1$ kΩ, $\beta=100$ and $V_{BE}=0.7$ V:

$$I_B=\frac{10-0.7}{470000}=19.79\ \mu\text{A}$$

$$I_C=100(19.79\ \mu\text{A})=1.979\text{ mA}$$

$$V_{CE}=10-(1.979\text{ mA})(1\text{ k}\Omega)=8.021\text{ V}$$

The result is consistent with active operation in this simplified model: the collector-emitter voltage is well above the small saturation voltage.

### 2. Always check the operating region

The assumed active-region current cannot exceed what the collector circuit can supply.

Approximate collector current at the edge of saturation:

$$I_{C(sat)}\approx\frac{V_{CC}-V_{CE(sat)}}{R_C}$$

If $\beta I_B$ demands more current than the collector circuit can provide, the transistor enters saturation. Then do not continue using $I_C=\beta I_B$ as the actual collector current.

### 3. Operating point (Q-point)

The DC operating point or Q-point is specified by the steady values of collector current and collector-emitter voltage:

$$(I_{CQ},V_{CEQ})$$

A suitable Q-point allows the desired signal variation without unwanted cutoff or saturation.

## Part B — MOSFET fundamentals

### 4. What is a MOSFET?

A metal-oxide-semiconductor field-effect transistor (MOSFET) is a voltage-controlled device. Its terminals are:
- Gate (G)
- Drain (D)
- Source (S)
- Body or substrate (B), often internally connected to source in discrete devices.

The gate is insulated from the channel by a thin oxide layer, so ideal DC gate current is approximately zero. Real devices have leakage and gate capacitance.

## 5. Enhancement n-channel MOSFET

An n-channel enhancement MOSFET is normally OFF when $V_{GS}=0$ in the simple enhancement-mode model.

When gate-to-source voltage exceeds threshold voltage $V_{th}$, a conducting channel forms. Increasing $V_{GS}$ above threshold strengthens the channel.

Key voltages:
- $V_{GS}$: gate-to-source voltage.
- $V_{DS}$: drain-to-source voltage.
- $V_{th}$: threshold voltage.

Threshold voltage is not the voltage at which a MOSFET is guaranteed to be fully ON. Use the datasheet's specified gate voltage for the required current and resistance.

## 6. MOSFET operating regions (qualitative)

For an enhancement nMOS:
- **Cutoff:** $V_{GS}<V_{th}$; channel is not strongly formed and drain current is very small in the ideal model.
- **Ohmic/linear region:** channel exists and the device behaves approximately like a voltage-controlled resistance for suitable conditions.
- **Saturation region:** drain current is relatively insensitive to $V_{DS}$ in the ideal long-channel model and is mainly controlled by gate overdrive.

For the ideal long-channel model, with $V_{GS}>V_{th}$:

Linear-region condition:

$$0\le V_{DS}<V_{GS}-V_{th}$$

Saturation-region condition:

$$V_{DS}\ge V_{GS}-V_{th}$$

These conditions are model-based; short-channel devices and practical circuit design require datasheet/model information.

## 7. BJT versus MOSFET

| Feature | BJT | MOSFET |
|---|---|---|
| Control | Base current | Gate voltage |
| Carriers | Bipolar | Majority-carrier device |
| Input current | Requires base current | Very small steady gate current |
| Input impedance | Generally lower | Generally very high |
| Common use | Amplification and switching | Switching and amplification |

## 8. Worked concept checks

1. In the fixed-bias example, why did we check $V_{CE}$ after calculating $I_C$? **Answer:** To verify the assumed active region is physically consistent.
2. What is a Q-point? **Answer:** The transistor's steady DC operating point.
3. Which MOSFET terminal controls channel formation? **Answer:** Gate.
4. Does an insulated MOSFET gate draw ideal steady DC current? **Answer:** No; ideal gate current is zero, though real devices have leakage.
5. Is threshold voltage the same as a guaranteed fully-ON gate voltage? **Answer:** No.
6. What is the MOSFET linear region also called? **Answer:** Ohmic or triode region.

**Quick revision:** BJT fixed bias: $I_B=(V_{CC}-V_{BE})/R_B$, $I_C=\beta I_B$, $V_{CE}=V_{CC}-I_CR_C$; always verify region. MOSFET is voltage-controlled; gate voltage controls channel formation.