# CY11002 — Unit VI Question Bank: Spectroscopy

**Course:** Engineering Chemistry  
**Unit:** VI — Spectroscopy

**Official unit scope:** Spectroscopy fundamentals and electromagnetic spectrum; IR, UV-Visible and NMR principles and applications in structure elucidation and material characterization.

**Question provenance:** Original practice and textbook-style questions based on the unit notes. These are not claimed to be exact textbook exercises or verified PYQs.

[Central exam-preparation hub](README.md) · [CY11002 course guide](course-guides/CY11002.md) · [Unit VI subject notes](../subjects/CY11002-Engineering-Chemistry/Unit-06-Spectroscopy/)

---

## 1. Syllabus checklist

- [ ] Meaning and scope of spectroscopy; radiation-matter interaction.
- [ ] Electromagnetic spectrum; wavelength, frequency, wavenumber and photon energy.
- [ ] Quantised molecular energy transitions: rotational, vibrational, electronic and nuclear spin.
- [ ] UV-Visible principle and electronic transitions.
- [ ] Chromophores, conjugation, bathochromic and hypsochromic shifts.
- [ ] Beer-Lambert law, absorbance, transmittance and concentration.
- [ ] UV-Visible instrumentation and applications.
- [ ] IR principle; stretching and bending vibrations.
- [ ] IR-active vibration and dipole-moment change.
- [ ] Functional-group and fingerprint regions; common absorption ranges.
- [ ] IR instrumentation, FTIR and applications.
- [ ] NMR principle, magnetic-field effect and radiofrequency absorption.
- [ ] Chemical shift, shielding, deshielding and TMS reference.
- [ ] Number of signals, integration and spin-spin splitting.
- [ ] Simple \(n+1\) rule and limitations.
- [ ] Combined use of UV-Visible, IR and NMR for structure elucidation.
- [ ] Spectroscopic material characterization.

## 2. Formula sheet

### 2.1 Electromagnetic radiation

$$c=\\nu\\lambda$$

$$E=h\\nu=\\frac{hc}{\\lambda}$$

- \(c\): speed of light, approximately \(3.00\\times10^8\\,m\\,s^{-1}\).
- \(\\nu\): frequency in Hz.
- \(\\lambda\): wavelength in metres.
- \(h\): Planck constant, approximately \(6.626\\times10^{-34}\\,J\\,s\).
- \(E\): energy per photon in joules.

Wavenumber:

$$\\widetilde{\\nu}=\\frac{1}{\\lambda}$$

For wavenumber in \(cm^{-1}\), wavelength must be in cm.

### 2.2 UV-Visible spectroscopy

Beer-Lambert law:

$$A=\\varepsilon lc$$

$$A=\\log_{10}\\left(\\frac{I_0}{I}\\right)=-\\log_{10}T$$

$$T=\\frac{I}{I_0},\\qquad \\%T=100T$$

- \(A\): absorbance (dimensionless).
- \(\\varepsilon\): molar absorptivity, commonly \(L\\,mol^{-1}\\,cm^{-1}\).
- \(l\): path length in cm.
- \(c\): concentration in \(mol\\,L^{-1}\).
- \(I_0\): incident intensity; \(I\): transmitted intensity.
- \(T\): transmittance as a fraction, not a percentage.

### 2.3 IR spectroscopy

Approximate diatomic harmonic-oscillator relation:

$$\\widetilde{\\nu}=\\frac{1}{2\\pi c}\\sqrt{\\frac{k}{\\mu}}$$

$$\\mu=\\frac{m_1m_2}{m_1+m_2}$$

- \(k\): bond force constant.
- \(\\mu\): reduced mass.
- Stronger bonds generally have higher vibrational wavenumbers; for comparable bonds, lower reduced mass generally gives higher wavenumber.

### 2.4 NMR spectroscopy

Chemical shift:

$$\\delta=\\frac{\\nu_{sample}-\\nu_{reference}}{\\nu_{spectrometer}}\\times10^6$$

The chemical shift is reported in ppm. TMS is commonly assigned \(0\\,ppm\).

For a simple first-order proton NMR signal:

$$\\text{number of lines}=n+1$$

where \(n\) is the number of equivalent neighbouring protons. This is a useful introductory rule, not a universal rule for complex spectra.

### 2.5 Degree of unsaturation

For a conventional neutral organic formula containing C, H, N and halogens:

$$DBE=\\frac{2C+2+N-H-X}{2}$$

Oxygen and sulfur are omitted; \(X\) is the total number of halogen atoms.

---

## 3. Core comparison tables

### 3.1 Electromagnetic spectrum and molecular transitions

| Region | Relative energy | Common interaction |
|---|---|---|
| Radiofrequency | Lower | Nuclear spin transitions in NMR |
| Microwave | Higher than radio | Molecular rotational transitions |
| Infrared | Higher than microwave | Molecular vibrations |
| Visible/UV | Higher than IR | Electronic transitions |
| X-ray/gamma | Very high | Inner-electron or nuclear processes |

From radio waves towards gamma rays, frequency and photon energy increase while wavelength decreases. Boundaries between regions are approximate and depend on convention.

### 3.2 UV-Visible, IR and NMR

| Feature | UV-Visible | IR | NMR |
|---|---|---|---|
| Radiation | UV and visible | Infrared | Radiofrequency |
| Main transition | Electronic | Vibrational | Nuclear spin |
| Main structural information | Chromophores and conjugation | Functional groups and bond environments | Distinct nuclear environments and neighbouring relationships |
| Common output | Absorbance vs wavelength | Absorbance/transmittance vs wavenumber | Chemical shift vs signal intensity |
| Typical application | Quantitative concentration analysis | Functional-group identification | Structure elucidation |

### 3.3 UV-Visible electronic transitions

| Transition | Description | General note |
|---|---|---|
| \(\\sigma\\rightarrow\\sigma^*\) | Bonding sigma to antibonding sigma | Usually high energy |
| \(n\\rightarrow\\sigma^*\) | Non-bonding to antibonding sigma | Often involves heteroatoms |
| \(\\pi\\rightarrow\\pi^*\) | Bonding pi to antibonding pi | Common in unsaturated/conjugated systems |
| \(n\\rightarrow\\pi^*\) | Non-bonding to antibonding pi | Common in groups such as carbonyl |

Increasing conjugation often lowers the relevant electronic energy gap and shifts absorption to longer wavelength (bathochromic/red shift). A shift to shorter wavelength is hypsochromic/blue shift.

### 3.4 IR regions and common bands

| Region/group | Approximate wavenumber (cm⁻¹) |
|---|---:|
| O–H, alcohol | 3200–3600, often broad |
| O–H, carboxylic acid | 2500–3300, very broad |
| N–H | 3300–3500 |
| C–H, alkane | 2850–3000 |
| C–H, alkene/aromatic | 3000–3100 |
| C≡N | 2210–2260 |
| C≡C | 2100–2260 |
| C=O | 1650–1800 |
| C=C | 1600–1680 |
| C–O | 1000–1300 |

Ranges are approximate. Identify functional groups using the overall spectrum, not a single isolated peak.

### 3.5 NMR interpretation

| Feature | Meaning |
|---|---|
| Number of signals | Number of distinct nuclear environments, subject to symmetry/overlap |
| Integration | Relative number of protons contributing to each \(^{1}H\) signal |
| Chemical shift | Electronic environment around a nucleus |
| Shielding | Electron density reduces effective magnetic field; generally lower ppm |
| Deshielding | Less shielding; generally higher ppm |
| Splitting | Coupling with neighbouring, non-equivalent nuclei |
| TMS | Common reference assigned 0 ppm |

---

## 4. Worked examples

### Example 1 — Frequency from wavelength

**Question (ORIGINAL-PRACTICE):** Calculate the frequency of radiation of wavelength \(500\\,nm\). Take \(c=3.00\\times10^8\\,m\\,s^{-1}\).

Convert:

$$500\\,nm=5.00\\times10^{-7}\\,m$$

$$\\nu=\\frac{c}{\\lambda}=\\frac{3.00\\times10^8}{5.00\\times10^{-7}}$$

$$\\boxed{\\nu=6.00\\times10^{14}\\,Hz}$$

### Example 2 — Photon energy

**Question (ORIGINAL-PRACTICE):** Find the energy per photon for frequency \(5.00\\times10^{14}\\,Hz\).

$$E=h\\nu$$

$$E=(6.626\\times10^{-34})(5.00\\times10^{14})$$

$$\\boxed{E=3.313\\times10^{-19}\\,J\\ per\\ photon}$$

### Example 3 — Wavenumber

**Question (ORIGINAL-PRACTICE):** Find the wavenumber for wavelength \(4.00\\,\\mu m\).

Convert to cm:

$$4.00\\,\\mu m=4.00\\times10^{-4}\\,cm$$

$$\\widetilde{\\nu}=\\frac{1}{4.00\\times10^{-4}}$$

$$\\boxed{\\widetilde{\\nu}=2500\\,cm^{-1}}$$

### Example 4 — Beer-Lambert law

**Question (ORIGINAL-PRACTICE):** A solution has \(\\varepsilon=250\\,L\\,mol^{-1}\\,cm^{-1}\), \(l=1.0\\,cm\) and \(c=0.0040\\,mol\\,L^{-1}\). Find absorbance.

$$A=\\varepsilon lc=250\\times1.0\\times0.0040$$

$$\\boxed{A=1.00}$$

### Example 5 — Concentration from absorbance

**Question (ORIGINAL-PRACTICE):** Absorbance is 0.48, molar absorptivity is \(120\\,L\\,mol^{-1}\\,cm^{-1}\), and path length is 1.0 cm. Find concentration.

$$c=\\frac{A}{\\varepsilon l}=\\frac{0.48}{120\\times1.0}$$

$$\\boxed{c=0.0040\\,mol\\,L^{-1}}$$

### Example 6 — Absorbance from percentage transmittance

**Question (ORIGINAL-PRACTICE):** Calculate absorbance when percentage transmittance is 20%.

$$T=\\frac{20}{100}=0.20$$

$$A=-\\log_{10}(0.20)$$

$$\\boxed{A\\approx0.699}$$

### Example 7 — NMR chemical shift

**Question (ORIGINAL-PRACTICE):** A signal is 360 Hz from the reference on a 90 MHz instrument. Calculate its chemical shift.

$$\\delta=\\frac{360}{90\\times10^6}\\times10^6$$

$$\\boxed{\\delta=4.0\\,ppm}$$

### Example 8 — Degree of unsaturation

**Question (ORIGINAL-PRACTICE):** Calculate DBE for \(C_4H_8O_2\).

$$DBE=\\frac{2(4)+2-8}{2}=1$$

**Answer:** One degree of unsaturation, consistent with one ring or one double bond (for example, a carbonyl).

---

## 5. Practice set A — short answers

1. **(2 marks)** Define spectroscopy.
2. **(2 marks)** State the relationship between wavelength and frequency.
3. **(2 marks)** Write the expression for photon energy.
4. **(3 marks)** Arrange radio, IR, visible, UV and X-rays in increasing frequency.
5. **(2 marks)** Match UV-Visible, IR and NMR with their principal molecular transitions.
6. **(2 marks)** What is a chromophore?
7. **(2 marks)** Define bathochromic and hypsochromic shifts.
8. **(2 marks)** State Beer-Lambert law.
9. **(2 marks)** Define absorbance and transmittance.
10. **(3 marks)** Why is a quartz cuvette commonly used for UV measurements?
11. **(3 marks)** List the main components of a UV-Visible spectrophotometer.
12. **(2 marks)** Distinguish single-beam and double-beam instruments.
13. **(2 marks)** State the principle of IR spectroscopy.
14. **(2 marks)** Distinguish stretching and bending vibrations.
15. **(2 marks)** What makes a molecular vibration IR-active?
16. **(2 marks)** Define functional-group and fingerprint regions.
17. **(3 marks)** What is FTIR? State one advantage.
18. **(2 marks)** State the principle of NMR spectroscopy.
19. **(2 marks)** What is chemical shift and what is its unit?
20. **(2 marks)** What is the role of TMS in NMR?

## 6. Practice set B — structured and long answers

21. **(5 marks)** Explain the electromagnetic spectrum and relate wavelength, frequency and photon energy.
22. **(5 marks)** Explain the principle of UV-Visible spectroscopy and the important electronic transitions.
23. **(5 marks)** Explain the effect of conjugation on UV-Visible absorption. Define bathochromic and hypsochromic shifts.
24. **(5 marks)** State and explain Beer-Lambert law, including its terms, assumptions and applications.
25. **(5 marks)** Draw/describe a UV-Visible spectrophotometer and explain the function of each component.
26. **(5 marks)** Explain the principle of IR spectroscopy and distinguish stretching from bending vibrations.
27. **(5 marks)** Explain the functional-group and fingerprint regions and discuss how IR bands support functional-group identification.
28. **(5 marks)** Describe FTIR instrumentation and explain why it is useful in material characterization.
29. **(5 marks)** Explain the principle of NMR spectroscopy, including nuclear spin in an external magnetic field.
30. **(5 marks)** Explain shielding, deshielding, chemical shift and the use of TMS.
31. **(5 marks)** Explain signal count, integration and spin-spin splitting in introductory proton NMR.
32. **(5 marks)** Explain the \(n+1\) rule with singlet, doublet, triplet and quartet examples. State its limitations.
33. **(6 marks)** Compare UV-Visible, IR and NMR spectroscopy in terms of principle, radiation, information and applications.
34. **(6 marks)** Explain how IR and NMR evidence can be combined to identify an unknown organic compound.
35. **(6 marks)** Discuss applications of spectroscopy in chemical analysis, structure elucidation and material characterization.

---

## 7. Numerical practice

36. **(4 marks)** Calculate the frequency of radiation of wavelength \(400\\,nm\). Use \(c=3.00\\times10^8\\,m\\,s^{-1}\).
37. **(4 marks)** Calculate photon energy for frequency \(6.0\\times10^{14}\\,Hz\). Use \(h=6.626\\times10^{-34}\\,J\\,s\).
38. **(4 marks)** Find the wavenumber corresponding to \(8.0\\,\\mu m\).
39. **(4 marks)** A solution has \(\\varepsilon=180\\,L\\,mol^{-1}\\,cm^{-1}\), \(l=1.5\\,cm\), and \(c=0.010\\,mol\\,L^{-1}\). Find absorbance.
40. **(4 marks)** A sample has absorbance 0.75, \(\\varepsilon=150\\,L\\,mol^{-1}\\,cm^{-1}\), and path length 1 cm. Find concentration.
41. **(4 marks)** Find absorbance when percentage transmittance is 5%.
42. **(4 marks)** On a 60 MHz NMR instrument, a signal is 180 Hz from the reference. Calculate its chemical shift.
43. **(4 marks)** Calculate DBE for \(C_5H_{10}O\).

---

## 8. Answer key and marking points

| Q | Expected answer / marking points |
|---|---|
| 1 | Study of interaction of electromagnetic radiation with matter. |
| 2 | \(c=\\nu\\lambda\); for fixed \(c\), frequency and wavelength are inversely proportional. |
| 3 | \(E=h\\nu=hc/\\lambda\). |
| 4 | Radio < IR < visible < UV < X-rays. |
| 5 | UV-Visible: electronic; IR: vibrational; NMR: nuclear spin. |
| 6 | Molecular group responsible for characteristic UV-Visible absorption. |
| 7 | Bathochromic: longer wavelength; hypsochromic: shorter wavelength. |
| 8 | \(A=\\varepsilon lc\). |
| 9 | \(A=\\log_{10}(I_0/I)\); \(T=I/I_0\). |
| 10 | Quartz transmits UV better than ordinary glass, which absorbs significant UV. |
| 11 | Source, monochromator, sample holder, detector, signal processor/display. |
| 12 | Single beam measures blank and sample separately; double beam compares sample/reference paths. |
| 13 | Absorption of IR radiation causes transitions between molecular vibrational levels. |
| 14 | Stretching changes bond length; bending changes bond angle. |
| 15 | Vibration must cause a change in dipole moment. |
| 16 | Functional-group region about 4000–1500 cm⁻¹; fingerprint region about 1500–400 cm⁻¹. |
| 17 | Uses an interferometer and Fourier transformation; rapid measurement/good signal quality. |
| 18 | Nuclei in a magnetic field absorb radiofrequency radiation to undergo spin-state transitions. |
| 19 | Relative resonance position; ppm. |
| 20 | Reference standard conventionally assigned 0 ppm. |
| 21 | Define spectrum, order regions, explain \(c=\\nu\\lambda\) and \(E=h\\nu\). |
| 22 | Electronic energy-level transitions and explain common \(\\sigma,\\pi,n\) transitions. |
| 23 | Conjugation often reduces energy gap and shifts absorption to longer wavelength; define both shifts. |
| 24 | State law, define variables, suitable dilute-solution conditions and quantitative use. |
| 25 | Correct labelled components and their functions. |
| 26 | Vibrational absorption, stretching/bending and dipole-moment requirement. |
| 27 | Approximate regions, characteristic bands, whole-spectrum interpretation. |
| 28 | Source, interferometer, sample, detector and Fourier processing; material/functional-group applications. |
| 29 | Nuclear spin energy levels split in external magnetic field; radiofrequency absorption induces transitions. |
| 30 | Electron shielding changes effective field; chemical shift relative to reference; TMS at 0 ppm. |
| 31 | Signal count = environments; integration = relative proton count; splitting = coupling. |
| 32 | \(n+1\) simple first-order rule; 0/1/2/3 neighbours give singlet/doublet/triplet/quartet; note limitations. |
| 33 | Correct side-by-side comparison of all three methods. |
| 34 | IR functional-group clues plus NMR environments/integration/splitting; require consistency. |
| 35 | Analytical quantification, identifying groups/structures and checking material composition/changes. |
| 36 | \(400\\,nm=4.00\\times10^{-7}\\,m\); \(\\nu=7.50\\times10^{14}\\,Hz\). |
| 37 | \(E=6.626\\times10^{-34}\\times6.0\\times10^{14}=3.98\\times10^{-19}\\,J\) per photon. |
| 38 | \(8.0\\,\\mu m=8.0\\times10^{-4}\\,cm\); wavenumber \(=1250\\,cm^{-1}\). |
| 39 | \(A=180\\times1.5\\times0.010=2.70\). |
| 40 | \(c=0.75/(150\\times1)=0.0050\\,mol\\,L^{-1}\). |
| 41 | \(T=0.05\); \(A=-\\log_{10}(0.05)=1.301\). |
| 42 | \(\\delta=(180/(60\\times10^6))\\times10^6=3.0\\,ppm\). |
| 43 | \(DBE=(2(5)+2-10)/2=1\). |

---

## 9. Combined structure-identification approach

When spectral information is supplied, use a consistent order:

1. Check molecular formula and calculate DBE if possible.
2. Use IR to identify likely functional groups from multiple bands.
3. Use NMR signal count to estimate distinct proton environments.
4. Use integration to estimate relative numbers of protons.
5. Use splitting to infer neighbouring-proton relationships in simple cases.
6. Use UV-Visible evidence as support for conjugation or chromophores.
7. Propose a structure only after checking that all observations agree.

### Illustrative example — ethyl ethanoate

Formula: \(C_4H_8O_2\).

$$DBE=\\frac{2(4)+2-8}{2}=1$$

- A strong carbonyl absorption and C–O-region bands support an ester.
- Three proton environments with integration \(3:2:3\) are consistent with three methyl, two methylene and three methyl hydrogens.
- An ethyl group commonly gives a triplet for \(CH_3\) and quartet for \(CH_2\) in a simple first-order spectrum.
- One plausible structure is ethyl ethanoate:

$$CH_3COOCH_2CH_3$$

This is an illustrative interpretation; real identification should use the complete spectra and experimental context.

---

## 10. Mini mock test — Unit VI

**Suggested time:** 60 minutes · **Total:** 30 marks. Original practice mock, not an official paper or verified PYQ.

### Section A — short answers (3 × 2 = 6 marks)

1. State the relation between wavelength and frequency.
2. Define the fingerprint region of an IR spectrum.
3. What is chemical shift and in which unit is it reported?

### Section B — structured answers (3 × 4 = 12 marks)

4. Explain Beer-Lambert law and define its terms.
5. Compare the principles and main uses of UV-Visible and IR spectroscopy.
6. Explain shielding, deshielding and the role of TMS in NMR.

### Section C — numericals/application (2 × 6 = 12 marks)

7. A solution has \(\\varepsilon=200\\,L\\,mol^{-1}\\,cm^{-1}\), path length 1.0 cm and concentration \(0.015\\,mol\\,L^{-1}\). Calculate absorbance. If transmittance is also asked, find it from the absorbance.

8. A compound has formula \(C_4H_8O_2\). Its IR spectrum shows a strong carbonyl band and C–O-region bands. Its simplified proton NMR has three environments with relative integration \(3:2:3\), including a triplet/quartet pair. Calculate DBE and suggest one plausible structure, explaining the evidence.

### Mock answer outline

1. \(c=\\nu\\lambda\); inverse relation for fixed wave speed.
2. Approximately 1500–400 cm⁻¹; complex molecule-specific pattern.
3. Relative resonance position, ppm.
4. \(A=\\varepsilon lc\), define absorptivity, path length and concentration.
5. Electronic transitions/chromophores vs molecular vibrations/functional groups.
6. Shielding lowers effective field and generally shifts lower ppm; deshielding generally higher ppm; TMS is 0 ppm reference.
7. \(A=200\\times1.0\\times0.015=3.0\). \(T=10^{-A}=10^{-3}=0.001\), or 0.1%.
8. DBE \(=(8+2-8)/2=1\). Ester evidence; triplet/quartet suggests ethyl group; ethyl ethanoate is plausible.

---

## 11. Common mistakes to avoid

1. Saying wavelength and frequency increase together in a fixed medium.
2. Mixing metres and centimetres in wavenumber calculations.
3. Forgetting that photon energy is per photon unless multiplied by Avogadro's constant.
4. Substituting percentage transmittance directly for fractional \(T\).
5. Treating Beer-Lambert law as universally exact at any concentration.
6. Assuming every UV-Visible absorption is a \(\\pi\\rightarrow\\pi^*\) transition.
7. Confusing bathochromic and hypsochromic shifts.
8. Assuming every molecular vibration is IR-active; dipole moment must change.
9. Identifying a functional group from one IR peak alone.
10. Treating the fingerprint region as a list of isolated universal peaks.
11. Confusing FTIR with UV-Visible instrumentation.
12. Confusing NMR chemical shift with signal integration.
13. Forgetting that TMS is conventionally at 0 ppm.
14. Applying \(n+1\) without checking whether the simple first-order assumptions are suitable.
15. Assuming UV-Visible alone normally establishes a complete molecular structure.
16. Proposing a structure that does not match the formula, IR and NMR evidence together.

## 12. Self-assessment tracker

| Skill | Not started | Learning | Standard questions | Application/numericals |
|---|---:|---:|---:|---:|
| Spectroscopy fundamentals | [ ] | [ ] | [ ] | [ ] |
| Electromagnetic spectrum | [ ] | [ ] | [ ] | [ ] |
| Frequency, wavelength and energy | [ ] | [ ] | [ ] | [ ] |
| UV-Visible principle/transitions | [ ] | [ ] | [ ] | [ ] |
| Beer-Lambert law | [ ] | [ ] | [ ] | [ ] |
| UV-Visible instrumentation | [ ] | [ ] | [ ] | [ ] |
| IR principle and vibrations | [ ] | [ ] | [ ] | [ ] |
| IR regions and functional groups | [ ] | [ ] | [ ] | [ ] |
| FTIR and material applications | [ ] | [ ] | [ ] | [ ] |
| NMR principle and chemical shift | [ ] | [ ] | [ ] | [ ] |
| NMR integration and splitting | [ ] | [ ] | [ ] | [ ] |
| Combined structure elucidation | [ ] | [ ] | [ ] | [ ] |

**Completion target:** explain the principles and applications of all three methods, solve radiation/Beer-Lambert/NMR numericals with correct units, interpret basic IR and proton-NMR clues, and combine evidence without overclaiming a structure.
