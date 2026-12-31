# CY11002 — Unit II Question Bank: Fuels and Petroleum

**Course:** Engineering Chemistry  
**Unit:** II — Fuel and Petroleum  
**Coverage:** Fuel classification; HCV and LCV; bomb calorimetry; biofuels; petroleum; knocking; octane and cetane numbers; petrochemicals.

**Question provenance:** The questions below are **ORIGINAL-PRACTICE** or **TEXTBOOK-STYLE**. They are not represented as exact textbook exercises or verified PYQs. Check the prescribed textbook edition and instructor material for assigned exercise numbers.

[Central exam-preparation hub](README.md) · [CY11002 course guide](course-guides/CY11002.md) · [Subject notes](../subjects/CY11002-Engineering-Chemistry/README.md)

---

## 1. Syllabus checklist

- [ ] Define fuels and state the characteristics of a good fuel.
- [ ] Classify fuels by physical state and origin.
- [ ] Explain complete/incomplete combustion.
- [ ] Distinguish proximate and ultimate analysis of coal.
- [ ] Define calorific value; compare HCV/GCV and LCV/NCV.
- [ ] Explain bomb calorimeter principle, parts, corrections and calculations.
- [ ] Apply the LCV relation and Dulong's formula when specified.
- [ ] Classify biofuels and explain bioethanol, biodiesel and biogas.
- [ ] Explain crude petroleum and fractional distillation.
- [ ] Distinguish separation, conversion and treating processes in refining.
- [ ] Explain knocking in SI engines.
- [ ] Define and compare octane and cetane numbers.
- [ ] Identify important petrochemical feedstocks and products.

## 2. High-value definitions and comparisons

| Term | Exam-ready meaning |
|---|---|
| Fuel | Substance that releases useful energy, usually heat, through a chemical reaction such as combustion. |
| Primary fuel | Fuel obtained from natural sources, e.g. coal, crude petroleum, natural gas. |
| Secondary fuel | Fuel produced by processing another fuel, e.g. coke, petrol, diesel. |
| Calorific value | Heat released by complete combustion of a unit quantity of fuel under specified conditions. |
| HCV / GCV | Includes heat recovered when product water vapour condenses. |
| LCV / NCV | Excludes the latent heat of condensation of product water vapour. |
| Biofuel | Fuel derived from biomass or biological material. |
| Knocking | Abnormal combustion involving pressure oscillations; in SI engines it is commonly associated with end-gas auto-ignition. |
| Octane number | Standardised measure of petrol's resistance to knocking in an SI-engine test. |
| Cetane number | Standardised measure of diesel ignition quality in a CI-engine test. |
| Petrochemical | Chemical derived from petroleum or natural-gas feedstocks. |

### Proximate vs ultimate analysis

| Proximate analysis | Ultimate analysis |
|---|---|
| Moisture | Carbon |
| Volatile matter | Hydrogen |
| Ash | Nitrogen |
| Fixed carbon (by difference) | Sulphur |
| Reports broad fuel-quality fractions | Reports elemental composition; oxygen is often found by difference |

[
\%\text{Fixed carbon}=100-(\%M+\%VM+\%Ash)
]

where (M) is moisture and (VM) is volatile matter.

## 3. Formula sheet

### 3.1 Higher and lower calorific value

[
LCV=HCV-0.09H L
]

- (H) = numerical hydrogen percentage by mass (e.g. 6 for 6%).
- (L) = latent heat of vaporisation of water, in the same energy-per-mass units as HCV.
- If (h) is the hydrogen mass fraction (e.g. 0.06), the equivalent expression is (LCV=HCV-9hL).
- Moisture already present in the fuel may require an additional deduction in a more complete calculation.

HCV is greater than LCV because HCV includes the heat recovered when combustion water vapour condenses.

### 3.2 Bomb calorimeter

A common calculation form is:

[
HCV=\frac{(W+w)C_w\Delta T+q_{cool}-q_c}{m}
]

where:
- (W) = mass of water,
- (w) = water-equivalent of calorimeter,
- (C_w) = specific heat capacity of water,
- (Delta T) = observed temperature rise,
- (q_{cool}) = cooling correction as energy,
- (q_c) = total fuse-wire, thread and acid corrections,
- (m) = mass of fuel burned.

If the question supplies a corrected temperature rise, do not add the cooling correction again. Check whether water-equivalent is expressed as mass or heat capacity before selecting the formula.

### 3.3 Dulong's formula

A commonly taught approximate estimate is:

[
HCV\;(\text{kcal/kg})=\frac{1}{100}[8080C+34500(H-\frac{O}{8})+2240S]
]

(C,H,O,S) are numerical mass percentages. Use the exact constants and units specified in the question or class notes.

### 3.4 Combustion equations

[
C+O_2\rightarrow CO_2
]

[
2H_2+O_2\rightarrow2H_2O
]

[
S+O_2\rightarrow SO_2
]

Incomplete combustion may produce CO and soot.

### 3.5 Biofuel reactions

Alcoholic fermentation:

[
C_6H_{12}O_6\rightarrow2C_2H_5OH+2CO_2
]

Transesterification converts triglycerides and an alcohol (commonly methanol) into fatty-acid esters (biodiesel) and glycerol.

---

## 4. Worked examples

### Example 1 — Proximate analysis

**Question (ORIGINAL-PRACTICE):** A coal sample contains 4% moisture, 28% volatile matter and 12% ash. Find fixed carbon.

[
\%FC=100-(4+28+12)=56\%
]

**Answer:** Fixed carbon = **56%**.

### Example 2 — LCV calculation

**Question (ORIGINAL-PRACTICE):** A fuel has HCV = 42,000 kJ/kg and hydrogen = 6% by mass. Take latent heat (L=2,400) kJ/kg. Estimate LCV using the stated approximation.

[
LCV=42000-(0.09\times6\times2400)
]

[
=42000-1296=40704\text{ kJ/kg}
]

**Answer:** (LCV=40,704\text{ kJ/kg}).

### Example 3 — Bomb calorimeter calculation

**Question (ORIGINAL-PRACTICE):** A test burns 0.8 g of fuel. Water mass is 2.0 kg, calorimeter water-equivalent is 0.4 kg, corrected temperature rise is 2.0°C, (C_w=4.2) kJ kg(^{-1}) °C(^{-1}), and total non-fuel corrections are 0.8 kJ. Find HCV.

Convert fuel mass: (m=0.0008\) kg.

[
Q=(2.0+0.4)\times4.2\times2.0=20.16\text{ kJ}
]

[
Q_f=20.16-0.8=19.36\text{ kJ}
]

[
HCV=\frac{19.36}{0.0008}=24200\text{ kJ/kg}
]

**Answer:** (24,200\text{ kJ/kg}).

### Example 4 — Dulong's formula

**Question (ORIGINAL-PRACTICE):** Estimate HCV for a fuel containing C = 80%, H = 6%, O = 8%, S = 2%.

[
H-\frac{O}{8}=6-1=5
]

[
HCV=\frac{1}{100}[8080(80)+34500(5)+2240(2)]
]

[
=\frac{646400+172500+4480}{100}=8233.8\text{ kcal/kg}
]

**Answer:** Approximate HCV = **8,233.8 kcal/kg**.

### Example 5 — Octane number interpretation

**Question (TEXTBOOK-STYLE):** What does an octane number of 90 mean?

**Answer:** In the traditional reference scale, the fuel has the same anti-knock performance in the specified test as a reference blend containing 90% iso-octane and 10% n-heptane by volume. It does not mean the tested petrol actually contains those percentages.

---

## 5. Practice set A — short answers

1. **(2 marks)** Define a fuel and state four characteristics of a good fuel.
2. **(2 marks)** Classify fuels by physical state with examples.
3. **(2 marks)** Distinguish primary and secondary fuels.
4. **(3 marks)** Differentiate proximate and ultimate analysis.
5. **(2 marks)** Define calorific value and state suitable units for solid, liquid and gaseous fuels.
6. **(2 marks)** Why is HCV greater than LCV?
7. **(3 marks)** State the principle of a bomb calorimeter.
8. **(3 marks)** Name the principal corrections applied in bomb calorimetry and explain why they are needed.
9. **(2 marks)** Define biofuel and give three examples.
10. **(2 marks)** What is transesterification?
11. **(3 marks)** Explain fractional distillation of crude petroleum.
12. **(2 marks)** Distinguish distillation and cracking.
13. **(2 marks)** Define knocking in an SI engine.
14. **(3 marks)** Define octane number and identify its traditional reference fuels.
15. **(3 marks)** Define cetane number and explain its relation to ignition delay.

## 6. Practice set B — structured and application questions

16. **(5 marks)** Discuss the desirable characteristics of a good fuel. Explain why fuel selection is an engineering trade-off.
17. **(5 marks)** Explain proximate analysis of coal and the significance of each reported quantity.
18. **(5 marks)** Explain the construction and working principle of a bomb calorimeter. Include a labelled schematic in your written answer.
19. **(5 marks)** Derive or explain the relationship between HCV and LCV, stating the meaning of every symbol and the assumptions used.
20. **(5 marks)** Explain bioethanol, biodiesel and biogas: feedstock, production principle and applications.
21. **(5 marks)** Describe the main stages of petroleum refining: separation, conversion and treating.
22. **(5 marks)** Explain knocking in SI engines, its effects and broad factors that influence it.
23. **(5 marks)** Compare octane and cetane numbers. Explain why a high value has a different meaning for petrol and diesel.
24. **(5 marks)** What are petrochemicals? Discuss ethylene, propylene, butadiene and benzene as feedstocks, with products.
25. **(5 marks)** A fuel has HCV 44,000 kJ/kg and hydrogen 5%. Use (L=2,400) kJ/kg to estimate LCV. Show units and working.

---

## 7. Answer key and marking points

| Q | Expected answer / marking points |
|---|---|
| 1 | Energy-releasing substance; high calorific value, controllable ignition/combustion, low ash/moisture, lower harmful emissions, economical and convenient handling. |
| 2 | Solid: coal/wood; liquid: petrol/diesel; gaseous: natural gas/biogas/hydrogen. |
| 3 | Primary: naturally occurring (coal, crude oil); secondary: processed (coke, petrol). |
| 4 | Proximate: moisture, volatile matter, ash, fixed carbon. Ultimate: elemental C, H, N, S and O. |
| 5 | Heat released by complete combustion per unit quantity; kJ/kg for solid/liquid and commonly kJ/m³ for gas at stated reference conditions. |
| 6 | HCV recovers latent heat when product water vapour condenses; LCV does not. |
| 7 | Known fuel mass burns in oxygen at nearly constant volume; water and calorimeter absorb heat; corrected temperature rise gives HCV. |
| 8 | Fuse-wire, thread and acid corrections account for heat not attributable solely to the fuel; cooling correction accounts for heat exchange with surroundings. |
| 9 | Fuel derived from biomass/biological material; bioethanol, biodiesel, biogas. |
| 10 | Reaction of triglycerides with alcohol to form fatty-acid esters and glycerol. |
| 11 | Heated crude oil enters a fractionating column; vapours condense at different levels according to boiling ranges, yielding fractions. |
| 12 | Distillation physically separates by boiling range; cracking chemically breaks larger hydrocarbons into smaller molecules. |
| 13 | Abnormal SI-engine combustion associated with end-gas auto-ignition and pressure oscillations. |
| 14 | SI anti-knock measure; traditional reference fuels: iso-octane = 100, n-heptane = 0. |
| 15 | CI ignition-quality measure related to ignition delay; higher cetane generally means shorter delay under the test. |
| 16 | Discuss energy content, ignition, controllability, purity, emissions, availability, cost, safety and equipment compatibility. |
| 17 | Explain moisture, volatile matter, ash and fixed carbon; include fixed-carbon calculation by difference and relevance. |
| 18 | Include bomb, sample cup, oxygen, ignition arrangement, water bucket, stirrer, thermometer, jacket; constant-volume combustion and heat balance. |
| 19 | Explain water formed from hydrogen and latent heat; (LCV=HCV-0.09HL) for H as percentage; state units and moisture caveat. |
| 20 | Bioethanol by fermentation; biodiesel by transesterification; biogas by anaerobic digestion. Explain feedstock and uses. |
| 21 | Separation: fractional distillation; conversion: cracking/reforming/isomerisation; treating: impurity removal such as hydrodesulphurisation. |
| 22 | Explain end-gas auto-ignition, pressure oscillations, noise, vibration, thermal/mechanical stress and influencing factors. |
| 23 | Octane = SI anti-knock resistance; cetane = CI ignition quality/shorter delay. Do not interchange meanings. |
| 24 | Define petrochemicals and connect feedstocks to examples: ethylene–PE; propylene–PP; butadiene–synthetic rubber; benzene–styrene/phenol. |
| 25 | (LCV=44000-(0.09\times5\times2400)=44000-1080=42,920\text{ kJ/kg}). |

---

## 8. Mini mock test — Unit II

**Suggested practice time:** 60 minutes · **Total:** 30 marks. This is an original practice test, not a verified PYQ or official paper pattern.

### Section A — short answers (3 × 2 = 6)

1. Distinguish HCV and LCV.
2. Define octane number.
3. State two differences between proximate and ultimate analysis.

### Section B — structured answers (3 × 4 = 12)

4. Explain the principle and working of a bomb calorimeter. Name two corrections.
5. Describe the production principles of bioethanol and biodiesel.
6. Explain fractional distillation and cracking. How do their purposes differ?

### Section C — long answers (2 × 6 = 12)

7. A fuel has HCV 40,000 kJ/kg and hydrogen content 7%. Use (L=2,400) kJ/kg to calculate LCV. Then explain the physical reason for the difference between HCV and LCV.
8. Explain knocking, octane number and cetane number. Compare their significance in SI and CI engines.

### Mock test marking outline

1. HCV includes condensation heat; LCV excludes it.
2. SI anti-knock quality compared with standard reference fuels.
3. Proximate gives moisture/volatile matter/ash/fixed carbon; ultimate gives elemental composition.
4. Constant-volume combustion, heat absorption, corrected temperature rise, two corrections.
5. Fermentation and transesterification with correct products.
6. Distillation separates; cracking chemically converts larger molecules.
7. (LCV=40000-(0.09\times7\times2400)=40000-1512=38,488\text{ kJ/kg}). Explain water-vapour latent heat.
8. Correct SI/CI distinction, abnormal combustion, reference scales and meanings.

---

## 9. Common mistakes to avoid

1. Confusing primary/secondary with solid/liquid/gas classification.
2. Mixing proximate analysis with ultimate analysis.
3. Forgetting to convert grams to kilograms in bomb-calorimeter calculations.
4. Subtracting corrections with the wrong sign or applying cooling correction twice.
5. Mixing up water-equivalent as a mass and as a heat capacity.
6. Using hydrogen percentage as a fraction, or vice versa, in the LCV formula.
7. Treating Dulong's formula as an exact measured value.
8. Calling fractional distillation a chemical reaction.
9. Confusing cracking with separation.
10. Treating bioethanol, biodiesel and biogas as products of the same process.
11. Saying high octane means high calorific value.
12. Reversing octane and cetane meanings.
13. Claiming all petroleum fractions have fixed boiling boundaries independent of crude and refinery conditions.

## 10. Self-assessment tracker

| Skill | Not started | Learning | Can answer standard | Can solve/application |
|---|---:|---:|---:|---:|
| Fuel classification and properties | [ ] | [ ] | [ ] | [ ] |
| Proximate and ultimate analysis | [ ] | [ ] | [ ] | [ ] |
| HCV and LCV | [ ] | [ ] | [ ] | [ ] |
| Bomb calorimeter numericals | [ ] | [ ] | [ ] | [ ] |
| Dulong's formula | [ ] | [ ] | [ ] | [ ] |
| Biofuels | [ ] | [ ] | [ ] | [ ] |
| Petroleum refining | [ ] | [ ] | [ ] | [ ] |
| Knocking and octane number | [ ] | [ ] | [ ] | [ ] |
| Cetane number | [ ] | [ ] | [ ] | [ ] |
| Petrochemicals | [ ] | [ ] | [ ] | [ ] |

**Completion target:** solve the calorimetry questions with correct units and corrections, explain all fuel comparisons without notes, and complete the mock test within the suggested time.
