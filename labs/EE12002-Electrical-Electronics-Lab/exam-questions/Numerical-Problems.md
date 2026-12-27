# EE12002 — Numerical Problem Set with Solutions

All values below are hypothetical practice data, not observations from an actual laboratory session. Use the exact assumptions stated in each question.

## Worked problems

### 1. Thevenin equivalent and load current

A linear network is represented by Vth = 18 V and Rth = 6 ohm. A load RL = 3 ohm is connected.

- Load current: IL = Vth / (Rth + RL) = 18 / 9 = **2 A**.
- Load voltage: VL = IL × RL = 2 × 3 = **6 V**.

### 2. Norton conversion

A network has Vth = 15 V and Rth = 5 ohm.

- Norton resistance: RN = Rth = **5 ohm**.
- Norton current: IN = Vth / Rth = 15 / 5 = **3 A**.

### 3. Superposition

A branch current receives contributions of +2.4 A and −0.9 A in the same chosen reference direction.

Total current = 2.4 − 0.9 = **1.5 A** in the reference direction.

### 4. Single-phase active power

A load takes 230 V RMS and 4 A RMS at power factor 0.75 lagging.

P = VI cos(phi) = 230 × 4 × 0.75 = **690 W**.

### 5. Three-ammeter method

For a standard three-ammeter arrangement, let the known non-inductive resistance be 20 ohm, total current I = 2.0 A, resistor current IR = 1.0 A and load current IL = 1.5 A.

P = R/2 × (I² − IR² − IL²)  
= 20/2 × (4 − 1 − 2.25)  
= 10 × 0.75 = **7.5 W**.

The result depends on the standard method assumptions and consistent RMS readings.

### 6. Balanced three-phase active power

A balanced load has line voltage 400 V, line current 5 A and power factor 0.8.

P = sqrt(3) × VL × IL × cos(phi)  
= 1.732 × 400 × 5 × 0.8  
= **about 2.77 kW**.

### 7. Star connection

A balanced star load is supplied at line voltage 415 V.

Phase voltage = VL / sqrt(3) = 415 / 1.732 = **about 239.6 V**.

### 8. Delta connection

A balanced delta load has line current 6 A.

Phase current = IL / sqrt(3) = 6 / 1.732 = **about 3.46 A**.

### 9. Frequency from time period

A waveform has period T = 2.5 ms = 0.0025 s.

f = 1/T = 1/0.0025 = **400 Hz**.

### 10. RMS value of a sinusoid

A zero-offset sinusoidal waveform has peak voltage 10 V.

Vrms = Vp / sqrt(2) = 10 / 1.414 = **about 7.07 V**.

### 11. Inverting op-amp

An ideal inverting amplifier has Rf = 40 kohm and Rin = 10 kohm.

Av = −Rf/Rin = −40/10 = **−4**.

For an input of 0.5 V, the ideal output is **−2 V**, provided the amplifier remains in its linear output range.

### 12. Non-inverting op-amp

An ideal non-inverting amplifier has Rf = 30 kohm and R1 = 10 kohm.

Av = 1 + Rf/R1 = 1 + 3 = **4**.

For an input of 0.25 V, the ideal output is **1 V**, provided the amplifier remains in its linear range.

## Unsolved practice

1. Vth = 24 V, Rth = 8 ohm and RL = 4 ohm. Find load current and load voltage.
2. Vth = 10 V and Rth = 2 ohm. Find the Norton equivalent.
3. Three source contributions are +1.2 A, +0.7 A and −0.4 A. Find the net response.
4. A single-phase load takes 220 V, 3 A at power factor 0.6. Find active power.
5. A balanced three-phase load has VL = 415 V, IL = 8 A and power factor 0.9. Find active power.
6. A waveform completes 25 cycles in 0.1 s. Find frequency and time period.
7. A zero-offset sinusoid has peak voltage 20 V. Find RMS voltage.
8. An inverting amplifier has Rf = 100 kohm and Rin = 20 kohm. Find ideal gain.
9. A non-inverting amplifier has Rf = 18 kohm and R1 = 6 kohm. Find ideal gain.
10. A Zener diode has a specified operating voltage of 5.1 V and current 10 mA. Find its nominal power dissipation at that operating point.

## Answer key

1. 2 A; 8 V.
2. IN = 5 A; RN = 2 ohm.
3. 1.5 A.
4. 396 W.
5. About 5.18 kW.
6. 250 Hz; 0.004 s (4 ms).
7. About 14.14 V.
8. −5.
9. 4.
10. 51 mW.

## Calculation checklist

- Convert mA to A, ms to s and kohm to ohm when required.
- Use line quantities with the balanced three-phase line formula.
- State whether a value is peak, peak-to-peak or RMS.
- Include the unit in every final answer.
- Check that the result is consistent with the stated assumptions.
