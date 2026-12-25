# Lesson 79 — Diodes and Rectifiers — Formula Sheet and Concept Checks

**Subject:** EE11002 — Electrical and Electronics Science  
**Use:** Last-minute revision and formula verification. Formulae are accompanied by assumptions and conceptual checks; they are not a substitute for the derivations in earlier lessons.

## Semiconductor and diode basics

- Conventional current in a forward-biased diode flows from anode to cathode.
- Approximate constant-drop model: use the stated forward drop (often around 0.7 V for a silicon diode in basic exercises); ideal model uses zero forward drop.
- Always check whether a problem asks for ideal or practical diode analysis.

## Rectifiers — ideal diode formulas, resistive load, no filter

- Half-wave average output: $V_{DC}=V_m/\pi$.
- Full-wave average output: $V_{DC}=2V_m/\pi$.
- Half-wave ripple frequency: $f$; full-wave ripple frequency: $2f$.
- For a centre-tapped full-wave rectifier, PIV per diode is $2V_m$ when $V_m$ denotes the peak voltage across one half-secondary.
- For a bridge rectifier, PIV per diode is $V_m$ when $V_m$ denotes the peak input across the complete secondary.
- Carefully identify what voltage the problem calls $V_m$ before applying a PIV formula.

## Zener regulation

- Series resistor current: $I_S=(V_{in}-V_Z)/R_S$.
- Load current: $I_L=V_Z/R_L$.
- Zener current: $I_Z=I_S-I_L$.
- Zener power: $P_Z=V_ZI_Z$; verify it remains within the device rating and that current remains in the regulation range.

## Concept checks

1. Why does a rectifier output contain ripple? The output is pulsating rather than perfectly constant DC.
2. Why does full-wave ripple frequency double? Both input half-cycles contribute output pulses.
3. What does a filter capacitor do? It stores and releases charge to reduce output variation.
4. What must be included in a practical bridge drop? Two forward-biased diode drops in the conducting path.
5. Can a Zener be connected without current limiting? No; a suitable series impedance is needed to keep current within safe limits.

## Exam traps

- Rectifier average-voltage formulas here assume ideal diodes and no smoothing filter.
- State the secondary-voltage definition used for PIV.
- Check Zener current at both minimum and maximum input/load conditions when asked to verify regulation.

## Revision routine

- [ ] Rewrite the formulae from memory and define every symbol.
- [ ] State the assumptions under which each formula is valid.
- [ ] Solve one numerical problem without looking at the worked examples.
- [ ] Explain the concept checks aloud and correct any uncertain answer.
