# Lesson 109 — Three-Phase Power and Instrumentation Numerical Masterclass

## Problem 1 — Balanced star load

A balanced star load has per-phase impedance \(6+j8\,\Omega\) and is connected to a 400 V line supply.

\[
|Z_{ph}|=\sqrt{6^2+8^2}=10\,\Omega
\]
\[
V_{ph}=\frac{400}{\sqrt3}=230.94\text{ V}
\]
\[
I_L=I_{ph}=\frac{230.94}{10}=23.094\text{ A}
\]
\[
\cos\phi=\frac6{10}=0.6\text{ lagging}
\]

\[
P=\sqrt3V_LI_L\cos\phi
=\sqrt3(400)(23.094)(0.6)
=9600\text{ W}
\]

## Problem 2 — Balanced delta load

A balanced delta load has a resistance of 30 Ω per phase on a 415 V line supply.

\[
V_{ph}=V_L=415\text{ V}
\]
\[
I_{ph}=\frac{415}{30}=13.833\text{ A}
\]
\[
I_L=\sqrt3I_{ph}\approx23.96\text{ A}
\]
\[
P=3V_{ph}I_{ph}=3(415)(13.833)\approx17.20\text{ kW}
\]

The load is purely resistive, so power factor is unity.

## Problem 3 — Energy meter

An energy meter records 1200 revolutions per kWh. A load causes 300 revolutions in 15 minutes. Find the energy used and average power.

\[
E=\frac{300}{1200}=0.25\text{ kWh}
\]
\[
t=15/60=0.25\text{ h}
\]
\[
P_{avg}=\frac{0.25}{0.25}=1\text{ kW}
\]

## Measurement reasoning

- Ammeter: series connection and low internal resistance.
- Voltmeter: parallel connection and high internal resistance.
- Wattmeter: current coil in series and pressure/voltage coil in parallel, following instrument terminal markings.
- Energy meter: measures accumulated energy, commonly in kWh.

## Practice

A balanced star load is supplied at 415 V line voltage. Its per-phase impedance is \(5+j12\,\Omega\). Find line current and power factor.

**Answer:** \(|Z|=13\,\Omega\), \(V_{ph}=415/\sqrt3=239.60\text{ V}\), \(I_L=18.43\text{ A}\), pf \(=5/13=0.3846\) lagging.