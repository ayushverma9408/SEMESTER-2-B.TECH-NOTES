# Lesson 27 — MOSFET Characteristics and Biasing

## 1. MOSFET terminals and control

A MOSFET has gate (G), drain (D), source (S) and body (B) terminals. The gate voltage controls the channel conductivity. In an n-channel enhancement MOSFET, a sufficiently positive gate-to-source voltage forms an electron channel.

Symbols:
- $V_{GS}$: gate-to-source voltage.
- $V_{DS}$: drain-to-source voltage.
- $I_D$: drain current.
- $V_{th}$: threshold voltage.

## 2. Output characteristics

The output characteristic is a family of curves showing $I_D$ versus $V_{DS}$ for different fixed values of $V_{GS}$.

For an enhancement nMOS:
- Below threshold, drain current is ideally almost zero.
- Above threshold, current initially increases with $V_{DS}$.
- At sufficiently large $V_{DS}$, the device enters saturation in the ideal long-channel model.

Increasing $V_{GS}$ above threshold generally increases the drain current.

## 3. Transfer characteristics

The transfer characteristic plots $I_D$ against $V_{GS}$ at a specified operating condition (commonly in saturation).

It shows that the gate voltage controls drain current. The exact curve depends on the MOSFET technology and operating region.

## 4. Long-channel square-law model

For an ideal long-channel enhancement nMOS, define overdrive voltage:

$$V_{OV}=V_{GS}-V_{th}$$

In saturation, neglecting channel-length modulation:

$$I_D=\frac{1}{2}k_n(V_{GS}-V_{th})^2$$

Here $k_n$ is the device transconductance parameter in this convention. Some textbooks define the parameter with the factor $1/2$ included, so always check the convention used.

In the linear region, one common ideal model is:

$$I_D=k_n\left[(V_{GS}-V_{th})V_{DS}-\frac{V_{DS}^2}{2}\right]$$

These equations are simplified models, not universal equations for every real MOSFET.

## 5. Region conditions

For enhancement nMOS:
- Cutoff: $V_{GS}\le V_{th}$.
- Linear/triode: $V_{GS}>V_{th}$ and $0\le V_{DS}<V_{OV}$.
- Saturation: $V_{GS}>V_{th}$ and $V_{DS}\ge V_{OV}$.

## 6. Biasing idea

Biasing means setting DC voltages and currents so the MOSFET operates in the desired region.

For a switching circuit:
- OFF state: choose gate voltage below threshold.
- ON state: choose a gate voltage that gives the required low on-resistance at the specified drain current.

Do not assume that a small amount above threshold guarantees a fully enhanced switch. Use the datasheet's $R_{DS(on)}$ specifications at the intended gate voltage.

## 7. BJT and MOSFET control comparison

A BJT's collector current is commonly related to base current in active-region analysis. A MOSFET's drain current is controlled primarily by gate-to-source voltage. The insulated gate draws very little steady DC current, but it has capacitance and requires charge during switching.

## 8. Worked model example

An ideal long-channel nMOS has $V_{th}=2$ V and $k_n=0.5$ mA/V². It is biased at $V_{GS}=4$ V and is in saturation.

$$V_{OV}=4-2=2\text{ V}$$

$$I_D=\frac12(0.5)(2)^2=1\text{ mA}$$

The result is based on the stated square-law model and parameter convention.

## 9. Practice questions

1. What does the output characteristic plot? **Answer:** $I_D$ versus $V_{DS}$ for fixed $V_{GS}$ values.
2. What is overdrive voltage? **Answer:** $V_{GS}-V_{th}$.
3. For $V_{GS}=3.5$ V and $V_{th}=1.5$ V, find overdrive. **Answer:** 2 V.
4. Name the three basic enhancement nMOS regions. **Answer:** Cutoff, linear/triode and saturation.
5. Why is threshold voltage not a sufficient ON-state design target? **Answer:** It marks channel onset, not necessarily a low-resistance fully enhanced state.
6. What controls MOSFET channel conductivity? **Answer:** Gate-to-source voltage.

**Quick revision:** $V_{OV}=V_{GS}-V_{th}$; output curve = $I_D$ vs $V_{DS}$; transfer curve = $I_D$ vs $V_{GS}$.