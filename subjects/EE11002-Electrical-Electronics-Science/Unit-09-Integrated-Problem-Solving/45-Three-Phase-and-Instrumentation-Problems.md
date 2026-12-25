# Lesson 45 — Three-Phase Systems and Instrumentation Problems

## 1. Three-phase formula sheet

Balanced star (Y):

\[
V_L=\sqrt3V_{ph},\qquad I_L=I_{ph}
\]

Balanced delta (Δ):

\[
V_L=V_{ph},\qquad I_L=\sqrt3I_{ph}
\]

Balanced three-phase real power:

\[
P=\sqrt3V_LI_L\cos\phi
\]

## Example 1 — Star load

A balanced star load has phase impedance magnitude 20 Ω and line voltage 400 V.

\[
V_{ph}=400/\sqrt3=230.94\ V
\]

\[
I_{ph}=I_L=230.94/20=11.55\ A
\]

## Example 2 — Three-phase power

For \(V_L=400\ V\), \(I_L=10\ A\), power factor 0.8:

\[
P=\sqrt3(400)(10)(0.8)\approx5.54\ kW
\]

## 2. Instrument connections

- Ammeter: series connection; ideal ammeter resistance is zero.
- Voltmeter: parallel connection; ideal voltmeter resistance is infinite.
- Wattmeter: current coil in series and pressure (voltage) coil in parallel.
- Energy meter: records energy, commonly in kWh.

## Example 3 — Energy consumption

A 1.5 kW appliance operates for 4 hours.

\[
E=Pt=1.5(4)=6\ kWh
\]

At ₹7 per kWh, energy cost is ₹42 (excluding fixed charges and taxes).

## Example 4 — Ammeter shunt

A meter movement has full-scale current 1 mA and resistance 100 Ω. Find the shunt for a 1 A range.

\[
R_s=\frac{I_mR_m}{I-I_m}
=\frac{0.001(100)}{1-0.001}\approx0.1001\ \Omega
\]

## Practice

1. In star, what is line current relative to phase current? **Answer:** Equal.
2. In delta, what is line voltage relative to phase voltage? **Answer:** Equal.
3. A 2 kW load runs 3 h. Find energy. **Answer:** 6 kWh.
4. Which instrument is connected in series? **Answer:** Ammeter.
5. Why is a voltmeter connected in parallel? **Answer:** To measure potential difference across a component.

## Important distinction

The \(\sqrt3\) relationships above apply to balanced three-phase systems. Do not apply them blindly to unbalanced loads.