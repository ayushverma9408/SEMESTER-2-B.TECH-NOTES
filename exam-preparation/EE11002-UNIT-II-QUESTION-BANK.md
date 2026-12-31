# EE11002 — Unit II Question Bank: AC Circuits

**Course:** Electrical and Electronics Science  
**Unit:** II — AC Circuits  
**Question provenance:** All questions in the practice sets and mock paper are original practice unless explicitly stated otherwise. They are **not verified PYQs** and are not claimed to be exact textbook exercises.

## 1. Syllabus and lesson checklist

Mapped to the Unit II outline in the EE11002 subject notes:

- [ ] AC fundamentals and sinusoidal waveforms
- [ ] Peak, peak-to-peak, average and RMS values
- [ ] Frequency, time period, angular frequency and phase difference
- [ ] Phasor representation; polar and rectangular forms
- [ ] AC behaviour of resistance, inductance and capacitance
- [ ] Inductive and capacitive reactance
- [ ] Impedance and phase angle
- [ ] Series RL, RC and RLC circuits; phasor voltage relationships
- [ ] Series resonance and resonant frequency
- [ ] Real, reactive and apparent power
- [ ] Power factor and power-factor correction concepts
- [ ] Balanced three-phase supply
- [ ] Star and delta line/phase relationships
- [ ] Balanced three-phase power

**Source lessons:** Lessons 06–11 in \`subjects/EE11002-Electrical-Electronics-Science/Unit-02-AC-Circuits/\`.

---

## 2. Formula sheet

### A. Sinusoidal quantities

For a sinusoid:

\[
x(t)=X_m\sin(\omega t+\phi)
\]

| Quantity | Formula |
|---|---|
| Frequency | \(f=1/T\) |
| Time period | \(T=1/f\) |
| Angular frequency | \(\omega=2\pi f=2\pi/T\) |
| Peak-to-peak value | \(X_{pp}=2X_m\) |
| RMS value (sine wave) | \(X_{rms}=X_m/\sqrt2=0.707X_m\) |
| Peak from RMS | \(X_m=\sqrt2X_{rms}\) |
| Full-cycle signed average | \(0\) |
| Positive half-cycle average | \(2X_m/\pi=0.637X_m\) |
| Phase time shift | \(\Delta t=(\Delta\phi/360^\circ)T\) |

### B. Phasors

\[
A\angle\theta=A\cos\theta+jA\sin\theta
\]

\[
a+jb=\sqrt{a^2+b^2}\angle\tan^{-1}(b/a)
\]

Use quadrant-aware angle calculation. Add/subtract in rectangular form; multiply/divide in polar form.

### C. R, L and C

| Element | Impedance | Phase relation |
|---|---|---|
| Resistor | \(Z_R=R\) | V and I in phase |
| Inductor | \(Z_L=jX_L\) | Current lags V by \(90^\circ\) |
| Capacitor | \(Z_C=-jX_C\) | Current leads V by \(90^\circ\) |

\[
X_L=2\pi fL=\omega L
\]

\[
X_C=\frac{1}{2\pi fC}=\frac{1}{\omega C}
\]

### D. Series circuits

\[
Z_{RL}=R+jX_L,\quad |Z_{RL}|=\sqrt{R^2+X_L^2}
\]

\[
Z_{RC}=R-jX_C,\quad |Z_{RC}|=\sqrt{R^2+X_C^2}
\]

\[
Z_{RLC}=R+j(X_L-X_C)
\]

\[
|Z|=\sqrt{R^2+(X_L-X_C)^2},\quad I=\frac{V}{|Z|}
\]

\[
\phi=\tan^{-1}\left(\frac{X_L-X_C}{R}\right)
\]

Positive \(\phi\): inductive, current lags. Negative \(\phi\): capacitive, current leads.

At series resonance:

\[
X_L=X_C,\quad f_r=\frac{1}{2\pi\sqrt{LC}},\quad Z=R
\]

For a fixed supply voltage, series-resonant current is maximum and power factor is unity.

### E. AC power (single phase)

\[
S=VI\quad(\mathrm{VA})
\]

\[
P=VI\cos\phi\quad(\mathrm W)
\]

\[
Q=VI\sin\phi\quad(\mathrm{var})
\]

\[
S^2=P^2+Q^2,\quad \mathrm{PF}=\cos\phi=P/S
\]

For a lagging inductive load, \(Q\) is positive under the usual convention; for a leading capacitive load, \(Q\) is negative.

### F. Balanced three-phase circuits

| Connection | Line/phase voltage | Line/phase current |
|---|---|---|
| Star (Y) | \(V_L=\sqrt3V_{ph}\) | \(I_L=I_{ph}\) |
| Delta (Δ) | \(V_L=V_{ph}\) | \(I_L=\sqrt3I_{ph}\) |

\[
P_{3\phi}=\sqrt3V_LI_L\cos\phi
\]

\[
Q_{3\phi}=\sqrt3V_LI_L\sin\phi,\quad
S_{3\phi}=\sqrt3V_LI_L
\]

**Assumption:** The above star/delta and three-phase power relations are for balanced systems.

---

## 3. Worked examples

### Example 1 — Frequency, time period and angular frequency

A sinusoidal source has frequency \(50\) Hz. Find its time period and angular frequency.

\[
T=\frac1f=\frac1{50}=0.02\text{ s}=20\text{ ms}
\]

\[
\omega=2\pi f=100\pi\approx314.16\text{ rad/s}
\]

**Answer:** \(T=20\) ms and \(\omega\approx314.16\) rad/s.

### Example 2 — RMS and peak values

A sine wave has RMS voltage \(120\) V. Find peak and peak-to-peak voltage.

\[
V_m=\sqrt2V_{rms}=1.4142(120)=169.71\text{ V}
\]

\[
V_{pp}=2V_m=339.42\text{ V}
\]

**Answer:** \(V_m\approx169.71\) V; \(V_{pp}\approx339.42\) V.

### Example 3 — Phase time difference

Two same-frequency signals at \(50\) Hz differ by \(45^\circ\). Find the time displacement.

\[
T=\frac1{50}=20\text{ ms}
\]

\[
\Delta t=\frac{45}{360}(20)=2.5\text{ ms}
\]

**Answer:** \(2.5\) ms. Identify lead/lag separately from the sign and reference.

### Example 4 — Phasor conversion and addition

Convert \(10\angle30^\circ\) to rectangular form and add \(4-j2\).

\[
10\angle30^\circ=10\cos30^\circ+j10\sin30^\circ
=8.660+j5
\]

\[
(8.660+j5)+(4-j2)=12.660+j3
\]

Magnitude and angle:

\[
|V|=\sqrt{12.660^2+3^2}\approx13.01
\]

\[
\theta=\tan^{-1}(3/12.660)\approx13.33^\circ
\]

**Answer:** \(12.660+j3\approx13.01\angle13.33^\circ\).

### Example 5 — Series RL circuit

A series RL circuit has \(R=30\,\Omega\), \(L=0.1\) H and a \(100\) V RMS, \(50\) Hz supply. Find current and phase angle.

\[
X_L=2\pi(50)(0.1)=31.416\,\Omega
\]

\[
|Z|=\sqrt{30^2+31.416^2}\approx43.44\,\Omega
\]

\[
I=100/43.44\approx2.302\text{ A}
\]

\[
\phi=\tan^{-1}(31.416/30)\approx46.3^\circ
\]

**Answer:** \(I\approx2.30\) A; current lags voltage by \(46.3^\circ\).

### Example 6 — Series RC circuit

A series RC circuit has \(R=40\,\Omega\), \(C=100\,\mu\mathrm F\), \(f=50\) Hz and \(V=100\) V RMS.

\[
X_C=\frac1{2\pi(50)(100\times10^{-6})}=31.831\,\Omega
\]

\[
|Z|=\sqrt{40^2+31.831^2}\approx51.11\,\Omega
\]

\[
I=100/51.11\approx1.956\text{ A}
\]

\[
|\phi|=\tan^{-1}(31.831/40)\approx38.5^\circ
\]

**Answer:** \(I\approx1.96\) A; current leads voltage by \(38.5^\circ\).

### Example 7 — Series RLC circuit

Given \(R=12\,\Omega\), \(X_L=20\,\Omega\), \(X_C=4\,\Omega\), and \(V=100\) V RMS:

\[
X=X_L-X_C=16\,\Omega
\]

\[
|Z|=\sqrt{12^2+16^2}=20\,\Omega
\]

\[
I=100/20=5\text{ A}
\]

\[
\phi=\tan^{-1}(16/12)=53.13^\circ
\]

**Answer:** \(I=5\) A; current lags by \(53.13^\circ\).

### Example 8 — Resonant frequency

For \(L=0.2\) H and \(C=50\,\mu\mathrm F\):

\[
f_r=\frac1{2\pi\sqrt{(0.2)(50\times10^{-6})}}
\approx50.33\text{ Hz}
\]

**Answer:** \(f_r\approx50.33\) Hz.

### Example 9 — Single-phase AC power

A load draws \(8\) A from a \(230\) V RMS source at \(0.8\) lagging power factor.

\[
S=VI=230(8)=1840\text{ VA}
\]

\[
P=S(0.8)=1472\text{ W}
\]

Since \(\sin\phi=0.6\):

\[
Q=S(0.6)=1104\text{ var}
\]

**Answer:** \(S=1.84\) kVA, \(P=1.472\) kW, \(Q=1.104\) kVAr lagging.

### Example 10 — Balanced star load

A balanced star load is supplied at \(415\) V line voltage. Each phase impedance is \(20\,\Omega\) and is purely resistive. Find phase voltage and line current.

\[
V_{ph}=\frac{415}{\sqrt3}\approx239.60\text{ V}
\]

\[
I_{ph}=\frac{239.60}{20}\approx11.98\text{ A}
\]

For star, \(I_L=I_{ph}\).

**Answer:** \(V_{ph}\approx239.6\) V; \(I_L\approx11.98\) A.

### Example 11 — Balanced delta load

A balanced delta load has phase impedance \(30\,\Omega\) and line voltage \(400\) V. Find phase and line currents.

\[
V_{ph}=V_L=400\text{ V}
\]

\[
I_{ph}=400/30=13.333\text{ A}
\]

\[
I_L=\sqrt3(13.333)\approx23.09\text{ A}
\]

**Answer:** \(I_{ph}\approx13.33\) A; \(I_L\approx23.09\) A.

### Example 12 — Balanced three-phase power

A balanced load draws \(12\) A at \(400\) V line voltage and \(0.8\) lagging power factor.

\[
P=\sqrt3(400)(12)(0.8)\approx6651\text{ W}
\]

**Answer:** \(P\approx6.65\) kW.

---

## 4. Practice question bank

All questions below are original practice questions.

### A. Short-answer and conceptual questions

1. Define an alternating quantity and state two differences between AC and DC.
2. Define frequency, time period and angular frequency, with units.
3. Distinguish peak, peak-to-peak, average and RMS values.
4. Why is the signed average of a pure sine wave zero over one complete cycle?
5. Explain the physical meaning of RMS voltage.
6. Define phase difference. What does it mean for current to lead voltage?
7. What information does a phasor represent? State the conditions under which phasor analysis is used.
8. Why is rectangular form convenient for adding phasors?
9. State the phase relation between voltage and current for pure R, pure L and pure C.
10. Define impedance and reactance. Give their units.
11. Explain how frequency affects \(X_L\) and \(X_C\).
12. What is series resonance? State its main circuit properties.
13. Define real, reactive and apparent power and state their units.
14. What is power factor? Distinguish leading and lagging power factors.
15. State the balanced star and delta line/phase relationships.
16. Why is the neutral current zero in a balanced star system?

### B. Numerical questions

17. A sinusoidal source has frequency \(25\) Hz. Calculate \(T\) and \(\omega\).
18. A sinusoidal current has peak value \(20\) A. Find RMS and peak-to-peak values.
19. A sine wave has RMS voltage \(200\) V. Find its peak value.
20. Two same-frequency waveforms at \(60\) Hz differ by \(72^\circ\). Find the time displacement.
21. Convert \(15\angle60^\circ\) into rectangular form.
22. Add \((6+j8)\) and \((3-j4)\). Give the result in rectangular and polar forms.
23. An inductor of \(0.15\) H is supplied at \(50\) Hz. Find \(X_L\).
24. A capacitor of \(80\,\mu\mathrm F\) is supplied at \(50\) Hz. Find \(X_C\).
25. A series RL circuit has \(R=6\,\Omega\), \(X_L=8\,\Omega\), and \(V=100\) V RMS. Find impedance, current and phase angle.
26. A series RC circuit has \(R=9\,\Omega\), \(X_C=12\,\Omega\), and \(V=100\) V RMS. Find impedance, current and phase relation.
27. A series RLC circuit has \(R=8\,\Omega\), \(X_L=20\,\Omega\), \(X_C=4\,\Omega\), and \(V=120\) V RMS. Find net reactance, impedance, current and phase angle.
28. Find resonant frequency for \(L=0.1\) H and \(C=100\,\mu\mathrm F\).
29. A single-phase load draws \(5\) A from \(200\) V at \(0.6\) lagging power factor. Find \(P,S,Q\).
30. A balanced star load has line voltage \(400\) V and phase impedance \(25\,\Omega\), purely resistive. Find phase voltage and line current.
31. A balanced delta load has line voltage \(415\) V and phase impedance \(20\,\Omega\), purely resistive. Find phase and line current.
32. A balanced three-phase load draws \(10\) A at \(415\) V and \(0.8\) power factor. Find total real power.
33. A balanced single-phase load consumes \(12\) kW at \(0.8\) lagging power factor. Find its reactive power.
34. A balanced three-phase load has \(P=12\) kW and power factor \(0.8\) lagging. Find \(Q\) and \(S\).

---

## 5. Detailed answer key

### A. Conceptual answers

1. AC changes magnitude periodically and reverses direction; DC has one direction and is constant or unidirectional. AC is commonly represented by a sinusoid, while ideal DC is constant.
2. Frequency is cycles per second (Hz); period is seconds per cycle (s); angular frequency is radians per second (rad/s).
3. Peak is maximum magnitude; peak-to-peak is the difference between positive and negative peaks; average is the signed mean over a stated interval; RMS is the square root of mean square.
4. The positive and negative signed areas cancel over a full cycle.
5. RMS is the equivalent DC value that produces the same average heating effect in a resistor.
6. Phase difference is angular displacement between same-frequency sinusoids. Current leads if it reaches a corresponding phase point earlier than voltage.
7. A phasor stores sinusoidal magnitude and phase. It is used for steady-state sinusoidal quantities of the same frequency in linear circuits.
8. Real and imaginary components can be added separately.
9. R: in phase. L: current lags voltage by \(90^\circ\). C: current leads voltage by \(90^\circ\).
10. Impedance is total AC opposition; reactance is the inductive or capacitive component of that opposition. Both are measured in ohms.
11. \(X_L=2\pi fL\) increases with frequency; \(X_C=1/(2\pi fC)\) decreases with frequency.
12. At series resonance \(X_L=X_C\), net reactance is zero, impedance equals \(R\), current is maximum for fixed voltage and power factor is unity.
13. Real power: W; reactive power: var; apparent power: VA.
14. PF is \(P/S=\cos\phi\). Lagging means current lags voltage; leading means current leads voltage.
15. Star: \(V_L=\sqrt3V_{ph}\), \(I_L=I_{ph}\). Delta: \(V_L=V_{ph}\), \(I_L=\sqrt3I_{ph}\).
16. Three equal current phasors separated by \(120^\circ\) have a zero vector sum.

### B. Numerical answers

17. \(T=1/25=0.04\) s \(=40\) ms; \(\omega=2\pi(25)=157.08\) rad/s.
18. \(I_{rms}=20/\sqrt2=14.14\) A; \(I_{pp}=40\) A.
19. \(V_m=200\sqrt2=282.84\) V.
20. \(T=1/60=16.667\) ms; \(\Delta t=(72/360)(16.667)=3.333\) ms.
21. \(15(\cos60^\circ+j\sin60^\circ)=7.5+j12.99\).
22. \(9+j4\). Magnitude \(=\sqrt{97}=9.849\); angle \(=\tan^{-1}(4/9)=23.96^\circ\). Result \(\approx9.849\angle23.96^\circ\).
23. \(X_L=2\pi(50)(0.15)=47.12\,\Omega\).
24. \(X_C=1/[2\pi(50)(80\times10^{-6})]=39.79\,\Omega\).
25. \(Z=6+j8\,\Omega\); \(|Z|=10\,\Omega\); \(I=100/10=10\) A; \(\phi=\tan^{-1}(8/6)=53.13^\circ\), current lags.
26. \(Z=9-j12\,\Omega\); \(|Z|=15\,\Omega\); \(I=100/15=6.667\) A; current leads by \(\tan^{-1}(12/9)=53.13^\circ\).
27. \(X=20-4=16\,\Omega\); \(|Z|=\sqrt{8^2+16^2}=17.889\,\Omega\); \(I=120/17.889=6.708\) A; \(\phi=\tan^{-1}(16/8)=63.435^\circ\), current lags.
28. \(f_r=1/[2\pi\sqrt{(0.1)(100\times10^{-6})}]\approx50.33\) Hz.
29. \(S=VI=200(5)=1000\) VA; \(P=1000(0.6)=600\) W; \(\sin\phi=0.8\), so \(Q=800\) var lagging.
30. \(V_{ph}=400/\sqrt3=230.94\) V; \(I_{ph}=230.94/25=9.238\) A; star means \(I_L=9.238\) A.
31. \(V_{ph}=415\) V; \(I_{ph}=415/20=20.75\) A; \(I_L=\sqrt3(20.75)=35.94\) A.
32. \(P=\sqrt3(415)(10)(0.8)=5.75\) kW (approximately).
33. \(\cos\phi=0.8\), \(\sin\phi=0.6\), \(\tan\phi=0.75\). \(Q=P\tan\phi=12(0.75)=9\) kVAr lagging.
34. \(S=P/0.8=15\) kVA; \(Q=S(0.6)=9\) kVAr lagging.

---

## 6. 50-mark mock examination

**Suggested time:** 90 minutes  
**Total:** 50 marks  
**Instructions:** Show formulas, substitutions, units and clear phasor/connection reasoning. The mock is original practice, not a past paper.

### Section A — Short answers (10 × 2 = 20 marks)

1. Define RMS value and state its relation to peak value for a sine wave. (2)
2. A sinusoid has frequency \(50\) Hz. Find its time period. (2)
3. State the phase relation between voltage and current in a pure capacitor. (2)
4. Define impedance and give its unit. (2)
5. What is the condition for series resonance? (2)
6. Define power factor. (2)
7. State the unit of reactive power. (2)
8. Write the line/phase voltage relation for a balanced star connection. (2)
9. Write the line/phase current relation for a balanced delta connection. (2)
10. Why is the signed average of a sine wave zero over a full cycle? (2)

### Section B — Problems (3 × 10 = 30 marks)

11. A series RL circuit has \(R=24\,\Omega\), \(L=0.1\) H and is supplied by \(120\) V RMS at \(50\) Hz. Calculate:
   - (a) inductive reactance,
   - (b) impedance magnitude,
   - (c) circuit current,
   - (d) phase angle and whether current leads or lags,
   - (e) power factor. (10)

12. A single-phase load takes \(12\) A from a \(230\) V RMS supply at \(0.8\) lagging power factor. Calculate:
   - (a) apparent power,
   - (b) real power,
   - (c) reactive power,
   - (d) phase angle,
   - (e) explain one benefit of improving the power factor while keeping real power fixed. (10)

13. A balanced three-phase star-connected load is supplied at \(415\) V line voltage. Each phase impedance is \(20\angle30^\circ\,\Omega\). Calculate:
   - (a) phase voltage,
   - (b) phase current,
   - (c) line current,
   - (d) power factor and its nature,
   - (e) total real power. (10)

### Mock answer outline

**Q1.** \(V_{rms}=V_m/\sqrt2\); RMS is the equivalent DC heating value.

**Q2.** \(T=1/50=0.02\) s \(=20\) ms.

**Q3.** Current leads voltage by \(90^\circ\).

**Q4.** Total opposition to AC; ohm (\(\Omega\)).

**Q5.** \(X_L=X_C\).

**Q6.** \(\mathrm{PF}=P/S=\cos\phi\).

**Q7.** var (volt-ampere reactive).

**Q8.** \(V_L=\sqrt3V_{ph}\).

**Q9.** \(I_L=\sqrt3I_{ph}\).

**Q10.** Positive and negative half-cycle signed areas cancel.

**Q11.**

\[
X_L=2\pi(50)(0.1)=31.416\,\Omega
\]

\[
|Z|=\sqrt{24^2+31.416^2}\approx39.54\,\Omega
\]

\[
I=120/39.54\approx3.035\text{ A}
\]

\[
\phi=\tan^{-1}(31.416/24)\approx52.63^\circ
\]

Current lags; \(\mathrm{PF}=\cos52.63^\circ\approx0.607\) lagging.

**Q12.**

\[
S=VI=230(12)=2760\text{ VA}=2.76\text{ kVA}
\]

\[
P=2760(0.8)=2208\text{ W}=2.208\text{ kW}
\]

\[
Q=2760(0.6)=1656\text{ var}=1.656\text{ kVAr}
\]

\[
\phi=\cos^{-1}(0.8)=36.87^\circ
\]

For fixed real power and voltage, higher PF reduces required RMS current and associated conductor losses.

**Q13.**

\[
V_{ph}=415/\sqrt3\approx239.60\text{ V}
\]

\[
I_{ph}=239.60/20=11.98\text{ A}
\]

For star, \(I_L=I_{ph}=11.98\) A.

The impedance angle is \(+30^\circ\), so the load is inductive and PF \(=\cos30^\circ=0.866\) lagging.

\[
P=\sqrt3(415)(11.98)(0.866)\approx7.46\text{ kW}
\]

---

## 7. Common mistakes and correction checklist

- [ ] Convert ms to seconds and \(\mu\mathrm F\) to farads before substitution.
- [ ] Do not confuse peak, peak-to-peak and RMS values.
- [ ] State the averaging interval when giving an average value.
- [ ] Use a consistent sine or cosine reference for phasor angles.
- [ ] Add/subtract phasors in rectangular form.
- [ ] Keep the sign of \(X_L-X_C\) when identifying inductive/capacitive behaviour.
- [ ] State explicitly whether current leads or lags voltage.
- [ ] Use RMS voltage/current in standard AC power formulas.
- [ ] Do not confuse W, var and VA.
- [ ] Apply star/delta formulas only after identifying the connection and confirming balance.
- [ ] Do not use line quantities where phase quantities are required.
- [ ] Include units and sensible rounding in every numerical answer.

## 8. Unit readiness tracker

| Skill | Not started | Practising | Exam-ready |
|---|:---:|:---:|:---:|
| AC waveform and RMS numericals | [ ] | [ ] | [ ] |
| Phase difference and phasors | [ ] | [ ] | [ ] |
| R/L/C reactance and impedance | [ ] | [ ] | [ ] |
| Series RL/RC/RLC analysis | [ ] | [ ] | [ ] |
| Resonance | [ ] | [ ] | [ ] |
| AC power and power factor | [ ] | [ ] | [ ] |
| Balanced star/delta | [ ] | [ ] | [ ] |
| Three-phase power | [ ] | [ ] | [ ] |
| Timed 50-mark mock | [ ] | [ ] | [ ] |

**Suggested mastery test:** Solve the 12 worked examples again without looking at the solutions, complete all 34 practice questions, then attempt the mock in 90 minutes. Maintain an error log for formula choice, sign/phase, arithmetic and units.

**Practical safety note:** This bank is for theory and exam calculations. Three-phase and mains-related practical work must be performed only in an approved, supervised laboratory using institutional procedures. It is not a guide to wiring, energising or measuring live circuits.
