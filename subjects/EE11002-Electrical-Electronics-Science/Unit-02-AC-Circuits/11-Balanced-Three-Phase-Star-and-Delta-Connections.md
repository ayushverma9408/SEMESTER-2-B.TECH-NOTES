# Lesson 11 — Balanced Three-Phase Star and Delta Connections

## 1. Three-phase supply

A balanced three-phase supply has three sinusoidal voltages of equal magnitude and frequency, separated by $120^\circ$.

$$V_{AN}=V_{ph}\angle0^\circ,\quad V_{BN}=V_{ph}\angle-120^\circ,\quad V_{CN}=V_{ph}\angle120^\circ$$

A balanced load has equal phase impedances: $Z_A=Z_B=Z_C$.

## 2. Star (Y) connection

One end of each phase impedance joins at a common neutral point; the other ends connect to the three lines.

For a balanced star load:

$$\boxed{V_L=\sqrt3V_{ph}},\qquad \boxed{I_L=I_{ph}}$$

Here, $V_L$ is line-to-line voltage, $V_{ph}$ is line-to-neutral phase voltage, $I_L$ is line current and $I_{ph}$ is phase current.

For the usual positive phase sequence, line voltage leads its corresponding phase voltage by $30^\circ$.

### Example 1

A star load is supplied at 400 V line voltage. Each phase impedance is $20\ \Omega$. Find phase voltage and line current.

$$V_{ph}=\frac{400}{\sqrt3}=230.94\text{ V}$$

$$I_{ph}=\frac{230.94}{20}=11.55\text{ A}$$

Since $I_L=I_{ph}$, line current is $11.55$ A.

## 3. Delta (Δ) connection

The three phase impedances are connected end-to-end to form a closed loop, with a line connected at each junction.

For a balanced delta load:

$$\boxed{V_L=V_{ph}},\qquad \boxed{I_L=\sqrt3I_{ph}}$$

For the usual positive phase sequence, line current is displaced by $30^\circ$ from the corresponding branch current.

### Example 2

A delta load is supplied at 400 V. Each phase impedance is $20\ \Omega$.

$$V_{ph}=V_L=400\text{ V}$$

$$I_{ph}=\frac{400}{20}=20\text{ A}$$

$$I_L=\sqrt3(20)=34.64\text{ A}$$

## 4. Star versus delta

| Quantity | Star (Y) | Delta (Δ) |
|---|---|---|
| Line voltage | $\sqrt3V_{ph}$ | $V_{ph}$ |
| Line current | $I_{ph}$ | $\sqrt3I_{ph}$ |
| Neutral point | Available | Not normally available |

## 5. Three-phase power

For a balanced three-phase load:

$$P=3V_{ph}I_{ph}\cos\phi=\sqrt3V_LI_L\cos\phi$$

$$Q=\sqrt3V_LI_L\sin\phi,\qquad S=\sqrt3V_LI_L$$

### Example 3

A balanced load draws 10 A at 400 V line voltage and 0.8 power factor.

$$P=\sqrt3(400)(10)(0.8)=5.54\text{ kW}$$

## 6. Practice questions

1. A star load has line voltage 415 V. Find phase voltage.
2. A delta load has phase impedance $15\ \Omega$ and line voltage 300 V. Find line current.
3. A star load has phase impedance $12\ \Omega$ and line voltage 360 V. Find line current.
4. A three-phase load draws 8 A at 415 V and 0.9 power factor. Find real power.
5. Why is neutral current zero for a balanced star load?

## 7. Answers

1. $415/\sqrt3=239.6$ V.
2. $I_{ph}=300/15=20$ A; $I_L=34.64$ A.
3. $V_{ph}=360/\sqrt3=207.85$ V; $I_L=207.85/12=17.32$ A.
4. $P=\sqrt3(415)(8)(0.9)=5.17$ kW.
5. Three equal current phasors separated by $120^\circ$ have zero vector sum.

**Exam caution:** The $\sqrt3$ relations assume a balanced system. Do not interchange line and phase quantities.