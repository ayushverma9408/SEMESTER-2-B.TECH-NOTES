# CY11002 — Unit V Question Bank: Water and Its Treatment

**Course:** Engineering Chemistry  
**Unit:** V — Water and Its Treatment

**Scope:** Water impurities and hardness; hardness measurement and units; water-softening methods; boiler scale and sludge; caustic embrittlement and boiler corrosion; industrial/domestic treatment; BOD and COD.

**Question provenance:** Original practice and textbook-style questions. These are not claimed to be exact textbook exercises or verified PYQs.

[Central exam-preparation hub](README.md) · [CY11002 course guide](course-guides/CY11002.md) · [Subject notes](../subjects/CY11002-Engineering-Chemistry/README.md)

---

## 1. Syllabus checklist

- [ ] Suspended, colloidal, dissolved and biological impurities.
- [ ] Hardness: causes, temporary/permanent/total hardness.
- [ ] Hardness units and expression as CaCO₃ equivalent.
- [ ] EDTA estimation of total hardness and endpoint.
- [ ] Lime-soda process: principles, reactions, merits and limitations.
- [ ] Zeolite/permutit process and regeneration.
- [ ] Ion-exchange/demineralisation process and resin regeneration.
- [ ] Boiler scale and sludge: formation, effects and prevention.
- [ ] Priming and foaming.
- [ ] Caustic embrittlement and boiler corrosion.
- [ ] Industrial/domestic water-treatment sequence.
- [ ] Coagulation, flocculation, sedimentation, filtration and disinfection.
- [ ] Desalination: reverse osmosis, electrodialysis and distillation.
- [ ] BOD, BOD₅ and COD; significance and comparison.
- [ ] BOD and COD numericals.

## 2. Formula sheet

### 2.1 Total hardness

$$\text{Total hardness}=\text{Temporary hardness}+\text{Permanent hardness}$$

For dilute water:

$$1\text{ mg/L}\approx1\text{ ppm}$$

### 2.2 CaCO₃ equivalent

$$\text{CaCO}_3\text{ equivalent (mg/L)}=\text{Salt concentration (mg/L)}\times\frac{50}{\text{Equivalent weight of salt}}$$

For common divalent calcium and magnesium salts:

$$=\text{Salt concentration}\times\frac{100}{\text{Molecular mass of salt}}$$

### 2.3 EDTA hardness calculation

For a standard EDTA titration:

$$\text{Hardness (mg/L as CaCO}_3)=\frac{V_E\times M_E\times100000}{V_S}$$

where \(V_E\) is EDTA volume in mL, \(M_E\) is EDTA molarity, and \(V_S\) is sample volume in mL. This form uses the 1:1 EDTA-to-metal-ion stoichiometry and CaCO₃ molar mass 100 g/mol.

Alternatively, if the EDTA factor is known:

$$\text{Hardness}=\frac{V_E\times F\times1000}{V_S}$$

where \(F\) is mg CaCO₃ equivalent per mL EDTA.

### 2.4 BOD₅

For a diluted sample without seed correction:

$$BOD_5=\frac{D_1-D_2}{P}$$

\(D_1\) = initial DO (mg/L); \(D_2\) = final DO after incubation (mg/L); \(P\) = decimal fraction of original sample in the diluted bottle.

### 2.5 COD

For the common dichromate/FAS titrimetric method:

$$COD\ (mg/L)=\frac{(A-B)\times N\times8000}{V}$$

\(A\) = blank FAS volume (mL); \(B\) = sample FAS volume (mL); \(N\) = FAS normality; \(V\) = sample volume (mL).

---

## 3. High-yield concept tables

### 3.1 Water impurities

| Type | Examples | Typical removal |
|---|---|---|
| Suspended | Sand, silt, clay | Sedimentation and filtration |
| Colloidal | Fine clay, metal hydroxides | Coagulation/flocculation followed by settling/filtration |
| Dissolved | Calcium, magnesium, chloride, sulphate | Softening, ion exchange, membrane or other suitable treatment |
| Biological | Bacteria, viruses, protozoa, algae | Suitable disinfection and treatment barriers |

### 3.2 Temporary and permanent hardness

| Temporary hardness | Permanent hardness |
|---|---|
| Mainly bicarbonates of Ca and Mg | Commonly chlorides and sulphates of Ca and Mg |
| Can be reduced by boiling | Not removed by ordinary boiling |
| Also called carbonate hardness in the usual introductory treatment | Often called non-carbonate hardness |

### 3.3 Water-softening methods

| Method | Principle | Main chemicals/material | Key limitation |
|---|---|---|---|
| Lime-soda | Chemical precipitation | Ca(OH)₂ and Na₂CO₃ | Sludge and filtration required |
| Zeolite | Na⁺ exchanged for Ca²⁺/Mg²⁺ | Sodium zeolite and brine | Does not remove all dissolved salts |
| Ion exchange | Cation and anion exchange | H-form and OH-form resins | Regeneration and feed-water control |

### 3.4 Scale and sludge

| Scale | Sludge |
|---|---|
| Hard, adherent deposit | Soft, loose deposit |
| Difficult to remove | Usually easier to remove by blowdown |
| Causes poor heat transfer and local overheating | Can obstruct circulation |
| Often forms on hot surfaces | Often collects in cooler/low-flow regions |

### 3.5 BOD and COD

| BOD | COD |
|---|---|
| Biological oxygen demand | Chemical oxygen demand |
| Microorganisms consume oxygen during biodegradation | Strong oxidant measures chemically oxidisable matter |
| Standard BOD₅ takes 5 days at 20°C | Common test is much faster |
| Affected by microbial activity and toxic substances | Less dependent on biological activity |
| Often lower than COD | Often equal to or greater than BOD |

---

## 4. Worked examples

### Example 1 — CaCO₃ equivalent

**Question (ORIGINAL-PRACTICE):** A sample contains 80 mg/L of CaSO₄. Calculate its hardness as CaCO₃ equivalent. Take molecular masses CaSO₄ = 136 and CaCO₃ = 100.

For a divalent salt:

$$\text{CaCO}_3\text{ equivalent}=80\times\frac{100}{136}$$

$$=58.82\text{ mg/L as CaCO}_3$$

**Answer:** \(58.82\text{ mg/L as CaCO}_3\).

### Example 2 — Total hardness

**Question (ORIGINAL-PRACTICE):** Water contains 100 mg/L CaCl₂ (molecular mass 111) and 60 mg/L MgSO₄ (molecular mass 120). Find total hardness as CaCO₃.

Calcium contribution:

$$100\times\frac{100}{111}=90.09\text{ mg/L}$$

Magnesium contribution:

$$60\times\frac{100}{120}=50.00\text{ mg/L}$$

Total:

$$90.09+50.00=140.09\text{ mg/L as CaCO}_3$$

### Example 3 — EDTA titration

**Question (ORIGINAL-PRACTICE):** A 50 mL water sample requires 12.5 mL of 0.010 M EDTA. Calculate total hardness as CaCO₃.

$$\text{Hardness}=\frac{12.5\times0.010\times100000}{50}$$

$$=250\text{ mg/L as CaCO}_3$$

**Answer:** \(250\text{ mg/L as CaCO}_3\).

### Example 4 — BOD₅

**Question (ORIGINAL-PRACTICE):** A diluted wastewater sample has initial DO 8.8 mg/L and final DO 4.8 mg/L after five days. The original sample is 5% of the diluted bottle. Find BOD₅.

$$P=0.05$$

$$BOD_5=\frac{8.8-4.8}{0.05}=80\text{ mg/L}$$

### Example 5 — COD

**Question (ORIGINAL-PRACTICE):** In a dichromate COD test, blank FAS titre \(A=18.0\) mL, sample titre \(B=10.0\) mL, FAS normality \(N=0.10\), and sample volume \(V=40\) mL. Calculate COD.

$$COD=\frac{(18-10)\times0.10\times8000}{40}$$

$$=160\text{ mg/L}$$

**Answer:** \(160\text{ mg/L}\).

### Example 6 — Choosing a treatment

**Question (ORIGINAL-PRACTICE):** Which process is most suitable when the aim is to remove most dissolved cations and anions to obtain demineralised water?

**Answer:** Ion-exchange demineralisation, using a cation exchanger followed by an anion exchanger (or a suitable mixed-bed arrangement).

---

## 5. Practice set A — short answers

1. **(2 marks)** Classify the main impurities present in natural water.
2. **(2 marks)** Define hardness of water.
3. **(3 marks)** Distinguish temporary and permanent hardness with examples.
4. **(2 marks)** Why is hardness expressed as CaCO₃ equivalent?
5. **(2 marks)** State the approximate relation between mg/L and ppm for dilute water.
6. **(2 marks)** Name the indicator and titrant commonly used in EDTA hardness estimation.
7. **(2 marks)** What is the endpoint colour change in the usual EDTA titration using Eriochrome Black T?
8. **(3 marks)** State the principle of the lime-soda process.
9. **(2 marks)** What is the role of soda ash in lime-soda softening?
10. **(2 marks)** State the principle of the zeolite process.
11. **(2 marks)** How is exhausted sodium zeolite regenerated?
12. **(3 marks)** Distinguish zeolite softening and ion-exchange demineralisation.
13. **(2 marks)** Define scale and sludge.
14. **(2 marks)** What are priming and foaming?
15. **(2 marks)** Define caustic embrittlement.
16. **(2 marks)** Name two causes of boiler corrosion.
17. **(3 marks)** List the main stages of conventional municipal water treatment.
18. **(2 marks)** Define reverse osmosis.
19. **(2 marks)** Define BOD and COD.
20. **(2 marks)** What is BOD₅?

## 6. Practice set B — structured and long answers

21. **(5 marks)** Explain the causes and types of hardness. Why is hardness reported as CaCO₃ equivalent?
22. **(5 marks)** Explain EDTA estimation of total hardness, including principle, buffer, indicator and endpoint.
23. **(5 marks)** Describe the lime-soda process with important reactions, advantages and limitations.
24. **(5 marks)** Explain the zeolite process, exchange reactions and regeneration.
25. **(5 marks)** Explain ion-exchange demineralisation with cation and anion resin reactions and regeneration.
26. **(5 marks)** Compare lime-soda, zeolite and ion-exchange processes.
27. **(5 marks)** Explain the formation, effects and prevention of boiler scale and sludge.
28. **(5 marks)** Explain priming, foaming, caustic embrittlement and boiler corrosion.
29. **(5 marks)** Describe the stages of a conventional water-treatment plant and the purpose of each stage.
30. **(5 marks)** Explain reverse osmosis, electrodialysis and distillation as desalination methods.
31. **(5 marks)** Define BOD and describe the principle and conditions of the BOD₅ test.
32. **(5 marks)** Explain COD determination using the dichromate method and state its significance.
33. **(5 marks)** Compare BOD and COD and explain their use in wastewater assessment.
34. **(6 marks)** A sample contains 120 mg/L CaCl₂ (molecular mass 111) and 48 mg/L MgSO₄ (molecular mass 120). Calculate total hardness as CaCO₃.
35. **(6 marks)** A 25 mL sample requires 10 mL of 0.01 M EDTA. Calculate hardness as CaCO₃.
36. **(6 marks)** A wastewater dilution has initial DO 9.0 mg/L, final DO 5.0 mg/L and sample fraction 0.08. Calculate BOD₅.
37. **(6 marks)** For a COD test, \(A=22.0\) mL, \(B=14.0\) mL, \(N=0.125\) and \(V=50.0\) mL. Calculate COD.
38. **(5 marks)** A water sample is hard and also contains dissolved non-hardness salts. Recommend a treatment method for softening only and another for demineralisation, with reasons.

---

## 7. Answer key and marking points

| Q | Expected answer / marking points |
|---|---|
| 1 | Suspended, colloidal, dissolved and biological impurities; one example each. |
| 2 | Reduced lather formation due mainly to dissolved Ca²⁺ and Mg²⁺. |
| 3 | Temporary: mainly bicarbonates, reduced by boiling. Permanent: commonly chlorides/sulphates, not removed by ordinary boiling. |
| 4 | Common equivalent basis for comparing and adding hardness contributions from different salts. |
| 5 | \(1\text{ mg/L}\approx1\text{ ppm}\). |
| 6 | EDTA titrant; Eriochrome Black T indicator in the common total-hardness method, buffered near pH 10. |
| 7 | Wine-red to blue. |
| 8 | Lime and soda convert hardness salts into precipitates removed by settling/filtration. |
| 9 | Supplies carbonate ions to precipitate calcium as CaCO₃. |
| 10 | Sodium ions in zeolite exchange with calcium and magnesium ions. |
| 11 | Pass concentrated NaCl brine through exhausted zeolite. |
| 12 | Zeolite exchanges Na⁺ for hardness ions; demineralisation uses cation and anion resins to remove most dissolved ions. |
| 13 | Scale: hard adherent deposit; sludge: soft loose deposit. |
| 14 | Priming: water droplets carried with steam; foaming: persistent bubbles on boiler-water surface. |
| 15 | Damage/cracking promoted by concentrated caustic alkali at susceptible stressed boiler regions. |
| 16 | Dissolved oxygen and dissolved carbon dioxide/acidic contaminants. |
| 17 | Screening, coagulation/flocculation, sedimentation, filtration and disinfection; aeration where required. |
| 18 | Pressure greater than osmotic pressure drives water through a semipermeable membrane from saline feed. |
| 19 | BOD: biological oxygen consumed in biodegradation; COD: oxygen equivalent of chemically oxidisable substances. |
| 20 | BOD measured over five days at 20°C under specified test conditions. |
| 21 | Explain bicarbonate vs chloride/sulphate sources, boiling behaviour and CaCO₃ equivalence. |
| 22 | Complexation of Ca²⁺/Mg²⁺ by EDTA at buffered pH; EBT wine-red to blue endpoint. |
| 23 | Lime/soda functions, balanced relevant reactions, precipitate removal, sludge and process limitations. |
| 24 | Na-zeolite exchange equations, brine regeneration and feed-water limitations. |
| 25 | H-form cation resin and OH-form anion resin, exchange equations, water formation and regeneration. |
| 26 | Compare principle, removed species, product quality, sludge/regeneration and limitations. |
| 27 | Deposits, heat-transfer loss, overheating, circulation problems, feed-water treatment and blowdown. |
| 28 | Correct definitions, causes and suitable prevention/control for all four troubles. |
| 29 | Correct sequence and function of each treatment stage. |
| 30 | RO pressure/membrane; electrodialysis electric field/ion-selective membranes; distillation evaporation/condensation. |
| 31 | Microbial oxygen consumption, five days/20°C, DO before/after, dilution and calculation assumptions. |
| 32 | Acidified dichromate oxidation, residual oxidant titration with FAS, formula and oxygen-equivalent result. |
| 33 | Biological vs chemical, time, scope, interferences and wastewater application. |
| 34 | CaCl₂: \(120(100/111)=108.11\); MgSO₄: \(48(100/120)=40.00\); total \(148.11\text{ mg/L as CaCO}_3\). |
| 35 | \(H=(10\times0.01\times100000)/25=400\text{ mg/L as CaCO}_3\). |
| 36 | \(BOD_5=(9-5)/0.08=50\text{ mg/L}\). |
| 37 | \(COD=((22-14)\times0.125\times8000)/50=160\text{ mg/L}\). |
| 38 | Zeolite or lime-soda for hardness reduction; ion-exchange demineralisation when both cations and anions must be removed. |

---

## 8. Important reactions

### Lime-soda process

Calcium bicarbonate:

$$Ca(HCO_3)_2+Ca(OH)_2\rightarrow2CaCO_3\downarrow+2H_2O$$

Magnesium bicarbonate (overall simplified form):

$$Mg(HCO_3)_2+2Ca(OH)_2\rightarrow Mg(OH)_2\downarrow+2CaCO_3\downarrow+2H_2O$$

Permanent calcium hardness:

$$CaCl_2+Na_2CO_3\rightarrow CaCO_3\downarrow+2NaCl$$

### Zeolite regeneration

$$CaZ+2NaCl\rightarrow Na_2Z+CaCl_2$$

### Ion exchange

Cation exchange:

$$2RH+Ca^{2+}\rightarrow R_2Ca+2H^+$$

Anion exchange:

$$R'OH+Cl^-\rightarrow R'Cl+OH^-$$

Neutralisation:

$$H^++OH^-\rightarrow H_2O$$

### Boiler corrosion

Dissolved carbon dioxide:

$$CO_2+H_2O\rightleftharpoons H_2CO_3$$

A simplified oxygen-related iron reaction:

$$2Fe+O_2+2H_2O\rightarrow2Fe(OH)_2$$

---

## 9. Mock test — Unit V

**Suggested time:** 60 minutes · **Total:** 30 marks. Original practice mock, not a verified PYQ or official paper pattern.

### Section A — short answers (3 × 2 = 6 marks)

1. Distinguish temporary and permanent hardness.
2. State the principle of zeolite softening.
3. Define BOD₅.

### Section B — structured questions (3 × 4 = 12 marks)

4. Calculate CaCO₃ equivalent of 68 mg/L CaSO₄. Take molecular mass 136.
5. Explain the difference between scale and sludge and give one effect of each.
6. Describe the stages of conventional municipal water treatment.

### Section C — long answers/numericals (2 × 6 = 12 marks)

7. Explain EDTA estimation of hardness and calculate hardness if 20 mL sample consumes 8 mL of 0.01 M EDTA.
8. A diluted wastewater sample has initial DO 8.5 mg/L, final DO 4.5 mg/L and sample fraction 0.10. Calculate BOD₅ and explain what the result indicates.

### Mock answer outline

1. Bicarbonates/boiling vs chlorides-sulphates/not removed by ordinary boiling.
2. Na⁺ exchange for Ca²⁺ and Mg²⁺.
3. Five-day, 20°C biological oxygen-demand test.
4. \(68(100/136)=50\text{ mg/L as CaCO}_3\).
5. Hard/adherent vs soft/loose; heat transfer vs circulation effects.
6. Screening, coagulation/flocculation, sedimentation, filtration, disinfection.
7. EDTA complexation, pH-10 buffer, EBT endpoint wine-red to blue; \(H=(8\times0.01\times100000)/20=400\text{ mg/L}\).
8. \(BOD_5=(8.5-4.5)/0.10=40\text{ mg/L}\); indicates biodegradable organic load under the test conditions.

---

## 10. Common mistakes to avoid

1. Treating all dissolved salts as causes of hardness; the principal ions are Ca²⁺ and Mg²⁺.
2. Claiming permanent hardness is removed by ordinary boiling.
3. Forgetting to convert a percentage sample fraction to a decimal in BOD calculations.
4. Mixing mg/L of a salt with mg/L as CaCO₃ equivalent.
5. Using molecular mass instead of equivalent weight in the general CaCO₃ formula.
6. Forgetting the EDTA titration buffer and indicator.
7. Reversing the EDTA endpoint colour change.
8. Saying zeolite removes all dissolved salts; it mainly exchanges hardness ions for sodium.
9. Confusing zeolite softening with full demineralisation.
10. Omitting regeneration reactions in long answers.
11. Calling sludge hard and adherent; that describes scale.
12. Confusing priming with foaming.
13. Treating filtration as a guaranteed disinfection step.
14. Claiming RO removes every contaminant under all conditions.
15. Assuming COD is always a fixed multiple of BOD.
16. Omitting units from hardness, BOD or COD results.

## 11. Self-assessment tracker

| Skill | Not started | Learning | Standard questions | Numericals/application |
|---|---:|---:|---:|---:|
| Water impurities | [ ] | [ ] | [ ] | [ ] |
| Hardness types and units | [ ] | [ ] | [ ] | [ ] |
| CaCO₃ equivalent calculations | [ ] | [ ] | [ ] | [ ] |
| EDTA method and numericals | [ ] | [ ] | [ ] | [ ] |
| Lime-soda process | [ ] | [ ] | [ ] | [ ] |
| Zeolite process/regeneration | [ ] | [ ] | [ ] | [ ] |
| Ion exchange/demineralisation | [ ] | [ ] | [ ] | [ ] |
| Boiler troubles | [ ] | [ ] | [ ] | [ ] |
| Industrial/domestic treatment | [ ] | [ ] | [ ] | [ ] |
| BOD and COD concepts | [ ] | [ ] | [ ] | [ ] |
| BOD/COD numericals | [ ] | [ ] | [ ] | [ ] |

**Completion target:** explain the three softening methods from memory, write the key exchange/precipitation reactions, solve CaCO₃-equivalent/EDTA/BOD/COD calculations with units, and compare BOD with COD clearly.
