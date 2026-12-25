# Lesson 53 — Three-Phase Systems and Instrumentation: Advanced Practice

**Level:** Challenging · **Focus:** star/delta, three-phase power, meter calculations

## 1. Three-phase relationships

For a balanced system:

| Connection | Line voltage | Line current |
|---|---:|---:|
| Star (Y) | \(V_L=\sqrt3V_{ph}\) | \(I_L=I_{ph}\) |
| Delta (Δ) | \(V_L=V_{ph}\) | \(I_L=\sqrt3I_{ph}\) |

Total real power:

\[
P=\sqrt3V_LI_L\cos\phi
\]

## 2. Worked problem A — Balanced star load (5 marks)

A balanced star-connected load is supplied by \(400\) V line voltage. Each phase has impedance \(20+j15\,\Omega\). Find line current and total real power.

\[
|Z_{ph}|=\sqrt{20^2+15^2}=25\,\Omega
\]

\[
V_{ph}=\frac{400}{\sqrt3}=230.94\text{ V}
\]

\[
I_L=I_{ph}=\frac{230.94}{25}=9.238\text{ A}
\]

Power factor \(=20/25=0.8\) lagging.

\[
P=\sqrt3(400)(9.238)(0.8)\approx5120\text{ W}
\]

## 3. Worked problem B — Delta load (5 marks)

A balanced delta load has phase impedance \(30\,\Omega\) resistive and is connected to a \(415\) V three-phase supply.

\[
V_{ph}=V_L=415\text{ V},\quad I_{ph}=415/30=13.833\text{ A}
\]

\[
I_L=\sqrt3(13.833)=23.96\text{ A}
\]

\[
P=\sqrt3(415)(23.96)=17.22\text{ kW}
\]

(Equivalently, \(P=3V_{ph}I_{ph}\) for this unity-power-factor load.)

## 4. Worked problem C — Energy meter (2–5 marks)

A \(2\) kW load operates for \(3.5\) hours.

\[
E=Pt=2(3.5)=7\text{ kWh}
\]

At a tariff of ₹6 per kWh, the energy charge is ₹42 (excluding fixed charges and taxes).

## 5. Worked problem D — Voltmeter range extension (5 marks)

A voltmeter movement has full-scale current \(I_m=1\) mA and internal resistance \(R_m=100\,\Omega\). Design a series resistance to measure up to \(10\) V.

\[
R_{total}=\frac{V}{I_m}=\frac{10}{0.001}=10\,000\,\Omega
\]

\[
R_s=R_{total}-R_m=10\,000-100=9.9\,k\Omega
\]

A voltmeter uses a high series resistance; an ammeter uses a low shunt resistance.

## 6. Exam practice

**Q1 (2 marks).** In star, \(V_L=415\) V. Find phase voltage.  
**Answer:** \(415/\sqrt3=239.6\) V (approximately).

**Q2 (5 marks).** A balanced three-phase load takes \(10\) A at \(400\) V and \(0.9\) power factor. Find real power.  
**Answer:** \(\sqrt3(400)(10)(0.9)=6.235\) kW.

**Q3 (5 marks).** Why is an ammeter connected in series and a voltmeter in parallel?  
**Answer:** The ammeter's low resistance measures branch current with little voltage drop; the voltmeter's high resistance measures terminal voltage while drawing little current.

## Common traps

- Applying star phase voltage to a delta load.
- Forgetting the \(\sqrt3\) factor in line/phase conversions.
- Writing kW·h as power rather than energy.
- Confusing meter movement resistance with required external multiplier/shunt.
