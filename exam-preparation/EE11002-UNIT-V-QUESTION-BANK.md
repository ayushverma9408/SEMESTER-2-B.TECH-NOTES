# EE11002 — Unit V Question Bank: Electronic Devices and Diodes

**Course:** Electrical and Electronics Science  
**Unit:** V — Electronic Devices and Diodes  
**Provenance:** Original syllabus-aligned practice; not verified PYQs.

## 1. Syllabus checklist

- [ ] Explain conductors, insulators and semiconductors using energy-band ideas.
- [ ] Distinguish intrinsic and extrinsic semiconductors.
- [ ] Explain N-type and P-type doping and majority/minority carriers.
- [ ] Describe PN-junction formation, depletion region and barrier potential.
- [ ] Explain forward and reverse bias.
- [ ] Interpret diode V-I characteristics and ideal, constant-drop and piecewise-linear models.
- [ ] Analyze simple diode-resistor circuits using a stated model.
- [ ] Explain half-wave rectification and calculate average/RMS output, ripple frequency and PIV.
- [ ] Explain centre-tapped and bridge full-wave rectifiers and compare their characteristics.
- [ ] Explain Zener reverse-breakdown operation and shunt voltage regulation.
- [ ] Calculate series, load and Zener currents and Zener power.
- [ ] Distinguish clippers and clampers and interpret their ideal waveform action.

## 2. Formula sheet

### Semiconductor and diode models

For a silicon diode, the common constant-drop approximation is $V_D\\approx0.7$ V; for germanium, approximately $0.3$ V. Values depend on operating conditions.

$$R_{DC}=\\frac{V_D}{I_D},\\qquad r_d=\\frac{\\Delta V_D}{\\Delta I_D}$$

### Half-wave rectifier (ideal diode, sinusoidal input)

$$V_{DC}=\\frac{V_m}{\\pi},\\quad V_{rms}=\\frac{V_m}{2}$$

$$I_{DC}=\\frac{I_m}{\\pi},\\quad I_{rms}=\\frac{I_m}{2}$$

$$f_{ripple}=f,\\qquad PIV=V_m$$

### Full-wave rectifier (ideal diode, sinusoidal output peak $V_m$)

$$V_{DC}=\\frac{2V_m}{\\pi},\\quad V_{rms}=\\frac{V_m}{\\sqrt2}$$

$$I_{DC}=\\frac{2I_m}{\\pi},\\quad I_{rms}=\\frac{I_m}{\\sqrt2}$$

$$f_{ripple}=2f$$

PIV per diode:
- Centre-tapped: $2V_m$, where $V_m$ is the peak across one half-secondary.
- Bridge: $V_m$, where $V_m$ is the peak across the complete secondary.

### Zener shunt regulator

$$I_S=\\frac{V_{in}-V_Z}{R_S},\\quad I_L=\\frac{V_Z}{R_L}$$

$$I_Z=I_S-I_L,\\qquad P_Z=V_ZI_Z$$

Regulation is maintained only while the Zener current and power remain within the specified device limits.

### Clamper

For effective clamping, a common design condition is:

$$RC\\gg T$$

where $T$ is the input period.

## 3. Worked examples

### Example 1 — Doping and carriers

A silicon crystal is doped with a pentavalent impurity. Identify the semiconductor type and majority carrier.

**Solution:** It is N-type. Electrons are majority carriers and holes are minority carriers.

### Example 2 — Simple silicon diode circuit

A 5 V source is in series with a silicon diode and a 1 kΩ resistor. Assume forward conduction and a 0.7 V diode drop.

$$I_D=\\frac{5-0.7}{1000}=\\boxed{4.3\\text{ mA}}$$

### Example 3 — Half-wave rectifier

An ideal half-wave rectifier has peak output 30 V and load 150 Ω.

$$V_{DC}=\\frac{30}{\\pi}=9.55\\text{ V}$$

$$V_{rms}=\\frac{30}{2}=15\\text{ V}$$

$$I_m=\\frac{30}{150}=0.2\\text{ A},\\quad I_{DC}=\\frac{0.2}{\\pi}=63.7\\text{ mA}$$

### Example 4 — Full-wave rectifier

An ideal full-wave rectifier has output peak 40 V and load 200 Ω.

$$V_{DC}=\\frac{80}{\\pi}=25.46\\text{ V}$$

$$V_{rms}=\\frac{40}{\\sqrt2}=28.28\\text{ V}$$

$$I_m=0.2\\text{ A},\\quad I_{DC}=\\frac{0.4}{\\pi}=0.1273\\text{ A}$$

At 50 Hz input, ripple frequency is 100 Hz.

### Example 5 — Bridge versus centre-tapped PIV

A full-wave bridge has 25 V peak across its complete secondary. Its ideal PIV per diode is 25 V. For a centre-tapped circuit with 25 V peak across each half-secondary, ideal PIV per diode is 50 V.

**Important:** Always state whether the given peak is across the complete secondary or one half-secondary.

### Example 6 — Zener regulator

A 15 V input feeds a 6 V Zener regulator through 450 Ω. The load is 1 kΩ.

$$I_S=\\frac{15-6}{450}=20\\text{ mA}$$

$$I_L=\\frac{6}{1000}=6\\text{ mA}$$

$$I_Z=20-6=14\\text{ mA}$$

$$P_Z=6(0.014)=\\boxed{84\\text{ mW}}$$

The operating point is valid only if the actual Zener ratings and minimum regulation current permit it.

### Example 7 — Clamper output range

An ideal input varies from −4 V to +4 V. Its peak-to-peak value is 8 V. An ideal positive clamper shifts the negative peak to 0 V, giving an output range approximately 0 V to +8 V.

### Example 8 — Diode model selection

A circuit has a 12 V source, 1 kΩ resistor and forward-oriented silicon diode. Under the constant-drop model:

$$I_D=\\frac{12-0.7}{1000}=\\boxed{11.3\\text{ mA}}$$

Under the ideal model, $I_D=12$ mA. State the model before calculating.

## 4. Practice questions

### A. One- and two-mark questions

1. Define a semiconductor.
2. Give two examples of elemental semiconductors.
3. What is an intrinsic semiconductor?
4. What is doping?
5. Name the majority carrier in N-type material.
6. Name the majority carrier in P-type material.
7. What is the depletion region?
8. What is barrier potential?
9. Define forward bias and reverse bias.
10. Sketch or describe the forward and reverse regions of a diode V-I characteristic.
11. State the ideal diode ON and OFF models.
12. Give the approximate constant forward drop of a silicon diode.
13. Define peak inverse voltage.
14. What is rectification?
15. Why is a half-wave output called pulsating DC?
16. State the ripple frequency of a full-wave rectifier.
17. Name the two common full-wave rectifier arrangements.
18. Why does a bridge rectifier not require a centre-tapped secondary?
19. What is a Zener diode?
20. What is the purpose of the series resistor in a Zener regulator?
21. Define a clipper.
22. Define a clamper.
23. What is the main difference between clipping and clamping?
24. Why is a large $RC$ time constant desirable in a clamper?

### B. Numerical and explanatory questions

25. A silicon diode is in series with a 9 V source and 2 kΩ resistor. Using the constant-drop model, find current.
26. A 10 V source, 0.7 V diode and 3.1 kΩ resistor are in series. Find current.
27. An ideal half-wave rectifier has peak output 18 V. Find average and RMS output voltages.
28. An ideal half-wave rectifier is supplied at 60 Hz. Find ripple frequency and PIV if peak input is 25 V.
29. A half-wave rectifier has peak load current 0.5 A. Find average and RMS load currents.
30. An ideal full-wave rectifier has peak output 32 V. Find average and RMS output voltages.
31. A full-wave rectifier is supplied at 50 Hz. Find ripple frequency.
32. A bridge rectifier has 40 V peak across the complete secondary. Find ideal PIV per diode.
33. A centre-tapped rectifier has 20 V peak across each half-secondary. Find ideal PIV per diode.
34. Compare half-wave and full-wave rectifiers in terms of average output, ripple frequency and use of input cycles.
35. A 12 V input feeds a 5.1 V Zener through 330 Ω. A 1 kΩ load is connected. Find series current, load current, Zener current and Zener power.
36. A 20 V source feeds an ideal 8 V Zener regulator through 600 Ω. The load current is 10 mA. Find Zener current and power.
37. Explain what happens to Zener current when load current increases while input and series resistor remain constant.
38. An input sine wave ranges from −6 V to +6 V. State the ideal output range after positive and negative clamping.
39. Distinguish a positive clipper from a negative clipper.
40. Explain why diode orientation must be identified before sketching a clipper output.
41. Explain how the capacitor behaves in a clamper circuit over successive half-cycles.
42. A diode has $V_D=0.65$ V and $I_D=5$ mA at an operating point. Find static resistance.
43. Over a small interval, diode voltage changes by 20 mV when current changes by 2 mA. Find dynamic resistance.
44. Explain why an ordinary diode should not be allowed to remain in uncontrolled reverse breakdown.

## 5. Answer key

1. A material whose conductivity lies between that of a conductor and an insulator and can be controlled by temperature and doping.
2. Silicon and germanium.
3. A pure semiconductor without intentional impurity doping.
4. Adding controlled impurity atoms to modify carrier concentration and conductivity.
5. Electrons.
6. Holes.
7. A region near a PN junction depleted of mobile majority carriers, containing fixed ionized dopants.
8. The built-in potential barrier across the depletion region.
9. Forward bias: P-side at higher potential than N-side; reverse bias: P-side at lower potential than N-side.
10. Forward current rises rapidly after the knee region; reverse current is small until breakdown.
11. Ideal ON: short circuit; ideal OFF: open circuit.
12. Approximately 0.7 V.
13. Maximum reverse voltage across a diode in the specified circuit condition.
14. Conversion of AC into unidirectional output.
15. Its polarity is unidirectional but its magnitude varies with time.
16. $2f$.
17. Centre-tapped and bridge.
18. Four diodes steer both half-cycles through the load in the same direction using a complete secondary winding.
19. A diode designed to operate in a specified reverse-breakdown region.
20. To limit current and protect the Zener/load.
21. A circuit that removes or limits a portion of a waveform.
22. A circuit that shifts a waveform's DC level.
23. A clipper changes/removes part of the waveform; a clamper shifts its level and ideally preserves peak-to-peak value.
24. It reduces capacitor discharge during a cycle and helps maintain the DC shift.
25. $(9-0.7)/2000=\\boxed{4.15\\text{ mA}}$.
26. $(10-0.7)/3100=\\boxed{3.0\\text{ mA}}$.
27. $V_{DC}=18/\\pi=\\boxed{5.73\\text{ V}}$; $V_{rms}=9$ V.
28. Ripple frequency = 60 Hz; PIV = 25 V.
29. $I_{DC}=0.5/\\pi=\\boxed{0.159\\text{ A}}$; $I_{rms}=0.25$ A.
30. $V_{DC}=64/\\pi=\\boxed{20.37\\text{ V}}$; $V_{rms}=32/\\sqrt2=\\boxed{22.63\\text{ V}}$.
31. 100 Hz.
32. 40 V.
33. 40 V.
34. Half-wave uses one half-cycle, has $V_{DC}=V_m/\\pi$ and ripple frequency $f$; full-wave uses both, has $V_{DC}=2V_m/\\pi$ and ripple frequency $2f$.
35. $I_S=(12-5.1)/330=20.91$ mA; $I_L=5.1/1000=5.1$ mA; $I_Z=15.81$ mA; $P_Z=5.1(0.01581)=\\boxed{80.6\\text{ mW}}$.
36. $I_S=(20-8)/600=20$ mA; $I_Z=20-10=10$ mA; $P_Z=8(0.01)=\\boxed{80\\text{ mW}}$.
37. Zener current decreases because the series current is approximately fixed and more current is drawn by the load. Regulation is lost if Zener current falls below its minimum.
38. Positive clamper: approximately 0 V to +12 V; negative clamper: approximately −12 V to 0 V.
39. A positive clipper limits/removes the positive portion; a negative clipper limits/removes the negative portion, subject to orientation and reference.
40. Diode direction and any bias source determine the conduction interval and clipping level.
41. The capacitor charges during one interval and retains most of its charge during the other when $RC\\gg T$, creating a DC shift.
42. $R_{DC}=0.65/0.005=\\boxed{130\\ \\Omega}$.
43. $r_d=0.020/0.002=\\boxed{10\\ \\Omega}$.
44. Excessive reverse-breakdown current can cause overheating and damage; current must be limited according to the device rating.

## 6. Fifty-mark mock examination

**Suggested time:** 90 minutes  
**Total:** 50 marks  
**Status:** Original mock paper, not a verified past paper.

### Section A — Very short answers (10 × 1 = 10)

1. Name the majority carrier in P-type material.
2. Define the depletion region.
3. State the approximate silicon diode drop in the constant-drop model.
4. What does PIV stand for?
5. State the ripple frequency of a half-wave rectifier.
6. Name one full-wave rectifier configuration.
7. What is the purpose of a Zener diode in a shunt regulator?
8. State the relation between Zener, series and load currents.
9. Define a clipper.
10. State the main action of a clamper.

### Section B — Short answers (5 × 4 = 20)

11. Explain intrinsic and extrinsic semiconductors and distinguish N-type from P-type.
12. Draw/describe the PN-junction depletion region and explain forward and reverse bias.
13. An ideal half-wave rectifier has peak output 24 V and load 120 Ω. Calculate average output voltage, RMS output voltage and average load current.
14. Compare centre-tapped and bridge full-wave rectifiers, including diode count and PIV reference.
15. Explain the operation of a Zener shunt regulator and the role of its series resistor.

### Section C — Long/numerical answers (2 × 10 = 20)

16. (a) Explain the V-I characteristic of a PN diode. (3)  
    (b) A 12 V source feeds a silicon diode and 1 kΩ resistor in series. Use the 0.7 V model to find current. (2)  
    (c) An ideal full-wave rectifier has peak output 30 V and input frequency 50 Hz. Find average output, RMS output and ripple frequency. (3)  
    (d) State the bridge rectifier PIV for a 30 V peak complete-secondary input. (2)

17. (a) Explain Zener breakdown operation and draw/describe a basic shunt regulator. (3)  
    (b) A 15 V input feeds a 5.1 V Zener through 470 Ω; a 1 kΩ load is connected. Calculate series current, load current and Zener current. (4)  
    (c) Distinguish clipper and clamper and state the purpose of $RC\\gg T$. (3)

### Mock-paper answer outline

- **Q1–10:** Holes; depleted mobile-carrier region; approximately 0.7 V; peak inverse voltage; $f$; centre-tapped or bridge; maintain approximately constant voltage; $I_S=I_Z+I_L$; limits waveform portion; shifts DC level.
- **Q11:** Intrinsic is undoped; extrinsic is doped. N-type has electrons as majority carriers; P-type has holes.
- **Q12:** Explain depletion region and barrier; forward bias reduces barrier and reverse bias increases it.
- **Q13:** $V_{DC}=24/\\pi=7.64$ V; $V_{rms}=12$ V; $I_{DC}=24/(120\\pi)=63.7$ mA.
- **Q14:** Centre-tapped uses two diodes and PIV $2V_m$ where $V_m$ is half-secondary peak; bridge uses four diodes and PIV $V_m$ where $V_m$ is complete-secondary peak.
- **Q15:** Series resistor limits current; Zener operates in controlled reverse breakdown and shares output voltage with load.
- **Q16(a):** Forward knee/rising current and small reverse leakage followed by breakdown. (b) $(12-0.7)/1000=11.3$ mA. (c) $V_{DC}=60/\\pi=19.10$ V; $V_{rms}=30/\\sqrt2=21.21$ V; ripple = 100 Hz. (d) 30 V.
- **Q17(a):** Controlled reverse-breakdown region, series resistor and parallel Zener/load. (b) $I_S=(15-5.1)/470=21.06$ mA; $I_L=5.1/1000=5.1$ mA; $I_Z=15.96$ mA. (c) Clipper cuts/limits; clamper shifts level; large time constant limits capacitor discharge between cycles.

## 7. Common mistakes

1. Treating N-type material as carrying only electrons; holes remain minority carriers.
2. Reversing the forward-bias polarity of a PN junction.
3. Treating a practical diode as exactly 0.7 V under all conditions.
4. Forgetting to state the diode model before solving a circuit.
5. Confusing average output with RMS output.
6. Using full-wave ripple frequency $f$ instead of $2f$.
7. Mixing the PIV definitions for centre-tapped and bridge rectifiers.
8. Forgetting the two conducting diode drops in a practical bridge path.
9. Assuming a Zener regulates even when its current is below the specified minimum.
10. Checking Zener current but forgetting Zener power.
11. Confusing a clipper (waveform limiting) with a clamper (DC-level shift).
12. Drawing clipper/clamper waveforms without checking diode orientation and reference polarity.

## 8. Readiness tracker

- [ ] I can explain intrinsic/extrinsic semiconductors and carrier types.
- [ ] I can draw and explain a PN junction in forward and reverse bias.
- [ ] I can interpret diode V-I curves and use all three simple models.
- [ ] I can solve diode-resistor circuits and verify the assumed state.
- [ ] I can calculate half-wave average, RMS, ripple frequency and PIV.
- [ ] I can compare centre-tapped and bridge rectifiers and use the correct PIV reference.
- [ ] I can solve Zener regulator current and power numericals.
- [ ] I can explain clipping and clamping with correct polarity.
- [ ] I can complete the mock paper within the suggested time.
- [ ] I have reviewed and corrected every error.

## Safety note

This bank is for theory and examination preparation. Do not use it as instructions to build, connect or energise mains-powered circuits, rectifiers or regulators. Practical work must use approved low-voltage training equipment and be supervised by a qualified instructor.
