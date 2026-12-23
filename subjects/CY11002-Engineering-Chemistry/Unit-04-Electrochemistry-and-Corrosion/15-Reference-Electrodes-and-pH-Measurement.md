# Lesson 15 — Reference Electrodes and pH Measurement

## 1. Why are reference electrodes needed?

The potential of a single electrode cannot be measured by connecting a voltmeter to that electrode alone. A second electrode with a known, stable potential is required.

A **reference electrode** provides a reproducible potential against which the potential of another electrode can be measured.

A good reference electrode should have:
- stable and reproducible potential,
- low temperature sensitivity,
- simple construction and maintenance,
- minimal polarisation when small measuring currents flow.

## 2. Standard hydrogen electrode (SHE)

The SHE is the primary reference electrode and is assigned a potential of 0.000 V under standard conditions.

Half-reaction:

$$2H^++2e^-\\rightleftharpoons H_2(g)$$

It uses a platinum surface, hydrogen gas and an acidic solution with unit hydrogen-ion activity.

Although fundamental, it is not always convenient for routine laboratory measurements because maintaining hydrogen gas and the required conditions can be difficult.

## 3. Calomel electrode

The calomel electrode uses mercury, mercurous chloride (calomel) and potassium chloride solution.

A simplified representation is:

$$Hg(l)|Hg_2Cl_2(s)|KCl(aq)$$

Its electrode reaction can be written:

$$Hg_2Cl_2(s)+2e^-\\rightleftharpoons2Hg(l)+2Cl^-(aq)$$

Its potential depends on chloride-ion activity, so the KCl concentration must be specified. Saturated calomel electrodes are commonly used as laboratory references, but mercury toxicity requires careful handling and disposal.

## 4. Silver/silver chloride electrode

This reference electrode consists of silver coated with silver chloride in a chloride-containing solution, commonly KCl.

Representation:

$$Ag(s)|AgCl(s)|Cl^-(aq)$$

Half-reaction:

$$AgCl(s)+e^-\\rightleftharpoons Ag(s)+Cl^-(aq)$$

It is widely used because it is convenient and avoids the mercury used in a calomel electrode. Its potential also depends on chloride-ion activity.

## 5. Comparison of reference electrodes

| Electrode | Main components | Key point |
|---|---|---|
| SHE | Pt, hydrogen gas, acidic solution | Primary reference; assigned 0 V |
| Calomel | Hg, Hg₂Cl₂, KCl | Stable reference; contains mercury |
| Ag/AgCl | Ag, AgCl, KCl | Common practical reference |

Reference potentials are quoted relative to SHE at a stated temperature and electrolyte concentration. Do not use a numerical reference potential without checking the conditions and convention in the question.

## 6. What is pH?

pH describes the acidity of an aqueous solution in terms of hydrogen-ion activity.

The rigorous definition is:

$$pH=-\\log_{10}a_{H^+}$$

For dilute solutions, hydrogen-ion activity is often approximated by its numerical concentration relative to the standard concentration, giving the familiar classroom form:

$$pH\\approx-\\log_{10}[H^+]$$

At about 25°C in dilute aqueous solutions:
- pH below 7: acidic,
- pH equal to 7: neutral,
- pH above 7: basic (alkaline).

The neutral pH depends on temperature because water's ionisation changes with temperature.

## 7. Solved pH examples

### Example 1

Find the approximate pH of a solution with \([H^+]=10^{-3}\\) mol L\(^{-1}\).

$$pH=-\\log_{10}(10^{-3})=3$$

The solution is acidic.

### Example 2

Find the approximate pH when \([H^+]=2.0\\times10^{-5}\\) mol L\(^{-1}\).

$$pH=-\\log_{10}(2.0\\times10^{-5})$$

$$pH=5-\\log_{10}2\\approx5-0.301=4.699$$

## 8. pH measurement using a glass electrode

A pH meter commonly uses a glass electrode sensitive to hydrogen-ion activity and a reference electrode (often combined in one probe).

The glass membrane develops a potential that depends on the solution's pH. The meter measures the potential difference and converts it to a pH reading after calibration.

### Basic measurement procedure

1. Calibrate the meter using suitable standard buffer solutions.
2. Rinse the probe with distilled or deionised water and gently blot excess liquid.
3. Immerse the sensing tip in the sample.
4. Allow the reading to stabilise.
5. Record the pH and temperature if required.
6. Rinse and store the electrode as recommended by its manufacturer.

Calibration is important because electrode response can drift with use and age.

## 9. pH and the Nernst equation

For the hydrogen electrode reaction:

$$2H^++2e^-\\rightleftharpoons H_2(g)$$

at fixed hydrogen pressure, the Nernst equation shows that electrode potential varies with hydrogen-ion activity. At 298 K, under standard hydrogen pressure:

$$E=-0.0591\\,pH$$

for the reduction potential relative to SHE, when the hydrogen-ion activity is represented by pH.

This relation is useful in understanding electrochemical pH measurement.

## 10. Exam-ready questions

**Q1. Why is a reference electrode required? (2 marks)**  
A single electrode potential cannot be measured independently. A reference electrode with stable known potential provides a comparison.

**Q2. Name two practical reference electrodes. (1 mark)**  
Calomel electrode and silver/silver chloride electrode.

**Q3. Define pH. (2 marks)**  
\(pH=-\\log_{10}a_{H^+}\), the negative logarithm of hydrogen-ion activity.

**Q4. Calculate pH if hydrogen-ion concentration is \(10^{-4}\\) M. (2 marks)**  
\(pH=-\\log_{10}(10^{-4})=4\).

## 11. Practice

1. Which reference electrode is assigned zero potential?
2. Which practical reference electrode contains mercury?
3. Name the reference electrode made from Ag and AgCl.
4. Find pH if \([H^+]=10^{-6}\\) M.
5. Why should a pH meter be calibrated?

**Answers:** 1. SHE. 2. Calomel electrode. 3. Silver/silver chloride electrode. 4. 6. 5. To correct for electrode response drift and obtain reliable readings.

## 12. One-minute revision

- Reference electrode: stable potential for comparison.
- SHE: primary reference, 0 V by convention.
- Calomel: Hg/Hg₂Cl₂/KCl.
- Ag/AgCl: silver, silver chloride and KCl.
- \(pH=-\\log_{10}a_{H^+}\).
- A pH meter needs calibration with standard buffers.
