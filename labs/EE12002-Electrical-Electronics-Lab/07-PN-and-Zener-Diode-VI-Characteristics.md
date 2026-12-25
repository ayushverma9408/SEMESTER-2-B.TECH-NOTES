# Experiment 7 — V–I Characteristics of PN-Junction and Zener Diodes

## Aim
To plot the forward- and reverse-bias V–I characteristics of a PN-junction diode and a Zener diode and compare their behaviour.

## Apparatus
Regulated current-limited DC supply, PN diode, Zener diode of specified rating, series current-limiting resistor, digital multimeters, breadboard and leads.

## Theory

### PN-junction diode
In forward bias, the p-side is at a higher potential than the n-side. Current is small initially and rises rapidly after the knee region. In reverse bias, only a small leakage current flows before breakdown; ordinary PN diodes must not be driven into breakdown unless specifically rated and instructed.

### Zener diode
A Zener diode is designed to operate in reverse breakdown within its specified current and power limits. In this region, voltage across it remains approximately \(V_Z\) over a range of current. A series resistor limits current:
\[
I_Z=\frac{V_S-V_Z}{R_S}
\]
for the simple reverse-biased supply-resistor-Zener arrangement, when the Zener is in regulation and no additional load is present.
Power must remain within the component rating:
\[
P_Z=V_ZI_Z.
\]

## Circuit concept
For forward characteristics, connect the diode in series with a current-limiting resistor and ammeter, with a voltmeter across the diode. For reverse PN measurements, use only the instructor-specified low-current setup and remain below the permitted reverse voltage. For Zener reverse characteristics, use a series resistor and current-limited source; connect the voltmeter across the Zener.

## Procedure
1. Identify diode type, polarity and rated limits from its marking/datasheet.
2. Assemble the forward-bias PN circuit with supply OFF and instructor approval.
3. Increase the source gradually within the lab procedure, recording diode voltage and current at each approved point.
4. Switch OFF and reverse the PN diode only with the supply isolated. Take reverse readings only within the specified safe range; do not attempt uncontrolled breakdown.
5. Assemble the Zener reverse-bias circuit with a series current-limiting resistor.
6. Increase the source only as directed, recording voltage and current while remaining within current and power ratings.
7. Switch OFF, remove the circuit and plot the measured data.

## Observation tables

**PN diode — forward bias**

| Reading | \(V_D\) (V) | \(I_D\) (mA) |
|---|---:|---:|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

**PN diode — reverse bias (within approved range)**

| Reading | Reverse voltage (V) | Reverse current (µA) |
|---|---:|---:|
| 1 | | |
| 2 | | |
| 3 | | |

**Zener diode — reverse bias**

| Reading | \(V_Z\) (V) | \(I_Z\) (mA) | \(P_Z=V_ZI_Z\) (mW) |
|---|---:|---:|---:|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

## Graph and analysis
Plot diode voltage on the horizontal axis and current on the vertical axis. Label forward and reverse regions and identify the knee region. For the Zener diode, identify the approximately regulated reverse-voltage region. Do not infer a breakdown value from data that never safely reached that region.

## Precautions and common errors
- Use a series current-limiting resistor and a current-limited supply.
- Confirm diode polarity before energizing.
- Never exceed maximum current, reverse voltage or power rating.
- Do not force an ordinary PN diode into reverse breakdown.
- Switch OFF before reversing connections or changing ranges.

## Viva questions
1. What is the depletion region?
2. What is forward bias?
3. Why is reverse current small in a PN diode?
4. What is knee voltage?
5. Why is a Zener diode operated in reverse breakdown?
6. Why is a series resistor necessary?
7. What does Zener dynamic resistance represent?
8. How do PN and Zener diodes differ in intended reverse operation?

## Result
The V–I characteristics were plotted from measured readings. Compare the PN diode’s forward conduction with the Zener diode’s controlled reverse-breakdown behaviour.

## Circuit diagrams — measurement concept

**Forward-bias characteristic**
\`\`\`text
 + DC ──[ current limit R ]──( A )──|>|── 0 V
                                  │   │
                                  └─( V )─┘
\`\`\`

**Reverse-bias Zener characteristic**
\`\`\`text
 + DC ──[ current limit R ]──( A )──|<|── 0 V
                                  Zener
                                  │   │
                                  └─( V )─┘
\`\`\`

The polarity shown is conceptual; verify the actual diode symbol, terminal markings and trainer arrangement before use. The current-limiting resistor is essential. Use only instructor-approved voltages and current limits.

## Idealized V–I curve illustrations

**Ordinary PN diode**
\`\`\`text
       I
       ↑             /
       │           _/
       │         _/
 ──────┼───────────────→ V_D
       │  small reverse leakage
       │──────
       │
\`\`\`

**Zener diode (reverse region shown to the left)**
\`\`\`text
       I
       ↑                 /
       │               _/
 ──────┼───────────────/──→ V
       │
       │
       │  │
       │  │  reverse breakdown near −V_Z
       ↓  │
\`\`\`

These sketches are not to scale. The Zener voltage is read in the reverse-breakdown region; do not force an ordinary PN diode into breakdown.
