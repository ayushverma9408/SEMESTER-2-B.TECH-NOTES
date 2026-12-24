# Lesson 23 — Zener Diode and Voltage Regulation

## 1. What is a Zener diode?

A Zener diode is designed to operate in reverse breakdown within its specified ratings. In this region, its voltage remains approximately constant over a useful range of current.

The nominal regulated voltage is called the Zener voltage, $V_Z$.

## 2. Basic shunt regulator

A basic regulator contains:
- DC input voltage $V_{in}$.
- Series resistor $R_S$.
- Zener diode reverse-connected across the load.
- Load resistance $R_L$ in parallel with the Zener.

The series resistor limits current. The Zener and load share approximately the same voltage:

$$V_L\approx V_Z$$

## 3. Current relationships

By KCL at the output node:

$$I_S=I_Z+I_L$$

Series resistor current:

$$I_S=\frac{V_{in}-V_Z}{R_S}$$

Load current:

$$I_L=\frac{V_Z}{R_L}$$

Therefore:

$$\boxed{I_Z=\frac{V_{in}-V_Z}{R_S}-\frac{V_Z}{R_L}}$$

For regulation, the Zener current must remain within its specified operating range.

## 4. Design checks

1. Calculate the series current.
2. Calculate load current.
3. Subtract load current from series current to obtain Zener current.
4. Check minimum Zener current needed for regulation.
5. Check maximum Zener current and power rating at the worst-case input/load condition.

Zener power:

$$P_Z=V_ZI_Z$$

Do not exceed the diode's rated power or current. A practical design includes component tolerances and temperature effects.

## 5. Worked example

A 12 V input supplies a 5.1 V Zener regulator through a 330 Ω resistor. The load is 1 kΩ. Assume idealized constant Zener voltage.

Series current:

$$I_S=\frac{12-5.1}{330}=0.02091\text{ A}=20.91\text{ mA}$$

Load current:

$$I_L=\frac{5.1}{1000}=5.1\text{ mA}$$

Zener current:

$$I_Z=20.91-5.1=15.81\text{ mA}$$

Zener power:

$$P_Z=5.1(0.01581)=0.0806\text{ W}$$

This operating point is acceptable only if it lies within the particular Zener's current and power ratings.

## 6. What happens when conditions change?

- If input voltage rises, series current tends to rise; the Zener takes the additional current, within limits.
- If load current rises, Zener current falls.
- If load current becomes too large, Zener current may fall below its regulation minimum and output voltage will no longer be regulated.
- If input rises or load becomes very light, Zener power may exceed its rating unless designed for the worst case.

## 7. Zener versus ordinary diode

| Ordinary diode | Zener diode |
|---|---|
| Usually used in forward conduction | Commonly used in reverse breakdown |
| Reverse breakdown is generally avoided | Designed for controlled reverse-breakdown operation |
| Used for rectification and switching | Used for reference and voltage regulation |

## 8. Practice questions

1. What is $V_Z$? **Answer:** Nominal reverse-breakdown voltage.
2. Why is $R_S$ required? **Answer:** To limit current.
3. A 15 V input feeds a 6 V Zener through 450 Ω. Find series current. **Answer:** $(15-6)/450=20$ mA.
4. If load current is 8 mA in Question 3, find Zener current. **Answer:** 12 mA.
5. Find Zener power for 6 V and 12 mA. **Answer:** 72 mW.
6. Can a Zener regulate if its current falls below the specified minimum? **Answer:** Not reliably; it leaves the intended regulation region.

**Quick revision:** $I_S=I_Z+I_L$; $I_S=(V_{in}-V_Z)/R_S$; $P_Z=V_ZI_Z$.