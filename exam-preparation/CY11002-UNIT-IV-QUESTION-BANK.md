# CY11002 — Unit IV Question Bank: Electrochemistry and Corrosion

**Course:** Engineering Chemistry  
**Unit:** IV — Electrochemistry and Corrosion  
**Coverage authority:** CY11002 subject Unit IV lessons 13–19 and the unit outline in the subject README.

**Question provenance:** Independently authored **ORIGINAL-PRACTICE** and **TEXTBOOK-STYLE** questions. These are not claimed to be exact textbook exercises or verified PYQs.

[Central exam-preparation hub](README.md) · [CY11002 course guide](course-guides/CY11002.md) · [Subject notes](../subjects/CY11002-Engineering-Chemistry/README.md)

---

## 1. Syllabus checklist

- [ ] Oxidation, reduction, oxidising and reducing agents; balancing redox half-reactions.
- [ ] Electrodes, electrode potential and standard electrode potential.
- [ ] Standard hydrogen electrode (SHE).
- [ ] Galvanic and electrolytic cells; anode and cathode.
- [ ] Daniell cell, cell notation and salt bridge.
- [ ] Standard cell EMF and its relation to Gibbs free energy.
- [ ] Nernst equation and concentration-dependent electrode/cell potential.
- [ ] Reference electrodes: SHE, calomel and silver/silver chloride.
- [ ] pH definition, pH measurement and glass electrode.
- [ ] Primary dry cell, secondary lead-acid battery and hydrogen-oxygen fuel cell.
- [ ] Corrosion: dry and wet; uniform, galvanic, pitting, crevice, intergranular and stress-corrosion cracking.
- [ ] Electrochemical corrosion: hydrogen-evolution and oxygen-absorption mechanisms.
- [ ] Differential aeration, factors affecting corrosion and corrosion effects.
- [ ] Corrosion control: design/material selection, coatings, cathodic/anodic protection and inhibitors.

## 2. Core concept map

| Topic | Key idea | Exam focus |
|---|---|---|
| Oxidation | Loss of electrons | Anodic half-reaction |
| Reduction | Gain of electrons | Cathodic half-reaction |
| Anode | Oxidation always occurs | Sign depends on cell type |
| Cathode | Reduction always occurs | Sign depends on cell type |
| Galvanic cell | Spontaneous redox reaction produces electricity | Anode negative, cathode positive |
| Electrolytic cell | External electricity drives a reaction | Anode positive, cathode negative |
| Salt bridge | Ionic path and charge balance | Does not carry electrons |
| Cell EMF | Open-circuit potential difference | Cathode reduction potential minus anode reduction potential |
| Nernst equation | Potential varies with reaction quotient | Correct Q and electron number |
| Reference electrode | Stable potential for comparison | SHE, calomel, Ag/AgCl |
| Battery | Reactants stored in the cell | Primary vs secondary |
| Fuel cell | Fuel and oxidant supplied continuously | Direct electrochemical conversion |
| Wet corrosion | Anodic and cathodic reactions in electrolyte | Metal dissolves at anode |
| Cathodic protection | Structure is made the cathode | Sacrificial anode or impressed current |

---

## 3. Formula sheet

### 3.1 Cell potential

Using tabulated standard **reduction** potentials:

$$E^\circ_{\text{cell}}=E^\circ_{\text{cathode}}-E^\circ_{\text{anode}}$$

A positive standard cell potential indicates spontaneity for the cell reaction as written under standard conditions.

### 3.2 Gibbs energy and cell potential

$$\Delta G=-nFE_{\text{cell}}$$

$$\Delta G^\circ=-nFE^\circ_{\text{cell}}$$

- \(n\): moles of electrons transferred per balanced reaction.
- \(F\): Faraday constant, approximately \(96485\ \text{C mol}^{-1}\).
- \(E\): cell potential in volts.

### 3.3 Nernst equation

General form:

$$E=E^\circ-\frac{RT}{nF}\ln Q$$

At 298 K:

$$E=E^\circ-\frac{0.0591}{n}\log_{10}Q$$

For a balanced reaction, construct \(Q\) from product activities over reactant activities, each raised to its stoichiometric power. Pure solids and pure liquids have activity 1.

### 3.4 pH

$$pH=-\log_{10}a_{H^+}$$

For dilute solutions, the classroom approximation is:

$$pH\approx-\log_{10}[H^+]$$

At about 25°C in dilute aqueous solution, pH below 7 is acidic, pH 7 neutral and pH above 7 basic. Neutral pH varies with temperature.

### 3.5 Corrosion half-reactions

Iron oxidation:

$$Fe\rightarrow Fe^{2+}+2e^-$$

Hydrogen evolution in acidic medium:

$$2H^++2e^-\rightarrow H_2$$

Oxygen reduction in neutral/alkaline water:

$$O_2+2H_2O+4e^-\rightarrow4OH^-$$

---

## 4. Worked examples

### Example 1 — Identify oxidation and reduction

**Question (ORIGINAL-PRACTICE):** For the reaction

$$Zn+Cu^{2+}\rightarrow Zn^{2+}+Cu$$

identify the species oxidised, reduced, oxidising agent and reducing agent.

**Solution:**

$$Zn\rightarrow Zn^{2+}+2e^-$$

Zinc loses electrons and is oxidised. It is the reducing agent.

$$Cu^{2+}+2e^-\rightarrow Cu$$

Copper(II) ions gain electrons and are reduced. They are the oxidising agent.

**Answer:** Zn is oxidised/reducing agent; \(Cu^{2+}\) is reduced/oxidising agent.

### Example 2 — Standard cell EMF

**Question (ORIGINAL-PRACTICE):** The standard reduction potentials are \(+0.34\) V for \(Cu^{2+}/Cu\) and \(-0.76\) V for \(Zn^{2+}/Zn\). Calculate the standard EMF of the Daniell cell.

$$E^\circ_{\text{cell}}=E^\circ_{\text{cathode}}-E^\circ_{\text{anode}}$$

$$=0.34-(-0.76)=1.10\text{ V}$$

**Answer:** \(1.10\) V. Copper is the cathode and zinc is the anode.

### Example 3 — Nernst equation

**Question (ORIGINAL-PRACTICE):** For the Daniell cell at 298 K, let \(E^\circ_{\text{cell}}=1.10\) V, \([Zn^{2+}]=0.10\) M and \([Cu^{2+}]=1.0\) M. Find the cell potential.

Overall reaction:

$$Zn+Cu^{2+}\rightarrow Zn^{2+}+Cu$$

$$Q=\frac{[Zn^{2+}]}{[Cu^{2+}]}=0.10,\qquad n=2$$

$$E=1.10-\frac{0.0591}{2}\log_{10}(0.10)$$

$$E=1.10+0.02955=1.12955\text{ V}$$

**Answer:** Approximately \(1.130\) V.

### Example 4 — Gibbs energy

**Question (ORIGINAL-PRACTICE):** Calculate \(\Delta G^\circ\) for a cell with \(n=2\) and \(E^\circ_{\text{cell}}=1.10\) V.

$$\Delta G^\circ=-nFE^\circ$$

$$=-2(96485)(1.10)=-212267\text{ J mol}^{-1}$$

**Answer:** Approximately \(-212.3\ \text{kJ mol}^{-1}\). The negative value indicates spontaneity under standard conditions.

### Example 5 — pH

**Question (ORIGINAL-PRACTICE):** Find the approximate pH of a dilute solution with \([H^+]=2.0\times10^{-5}\) M.

$$pH=-\log_{10}(2.0\times10^{-5})$$

$$=5-\log_{10}2\approx5-0.301=4.699$$

**Answer:** \(pH\approx4.70\), so the solution is acidic at about 25°C.

### Example 6 — Corrosion half-reactions

**Question (ORIGINAL-PRACTICE):** Write the anodic and cathodic reactions for iron corrosion in neutral, aerated water.

Anode:

$$Fe\rightarrow Fe^{2+}+2e^-$$

Cathode:

$$O_2+2H_2O+4e^-\rightarrow4OH^-$$

The ferrous ions may then react:

$$Fe^{2+}+2OH^-\rightarrow Fe(OH)_2$$

Further oxidation and hydration form rust products.

**Answer:** Iron oxidation occurs at the anode; oxygen reduction occurs at the cathode.

---

## 5. Practice set A — short answers

1. **(2 marks)** Define oxidation and reduction in terms of electron transfer.
2. **(2 marks)** Define oxidising agent and reducing agent.
3. **(2 marks)** What are anode and cathode?
4. **(3 marks)** Distinguish galvanic and electrolytic cells.
5. **(2 marks)** What is standard electrode potential?
6. **(2 marks)** State the standard potential assigned to SHE.
7. **(3 marks)** State three functions of a salt bridge.
8. **(2 marks)** Write the cell notation of a Daniell cell.
9. **(2 marks)** State the formula for standard cell EMF using reduction potentials.
10. **(2 marks)** State the relation between Gibbs energy and cell potential.
11. **(3 marks)** Write the Nernst equation at 298 K and define its symbols.
12. **(2 marks)** Why are pure solids omitted from the reaction quotient?
13. **(3 marks)** Compare SHE, calomel and Ag/AgCl reference electrodes.
14. **(2 marks)** Define pH.
15. **(3 marks)** Explain why a pH meter requires calibration.
16. **(2 marks)** Distinguish primary and secondary cells.
17. **(3 marks)** State the main components and classification of a zinc-carbon dry cell.
18. **(3 marks)** State the electrode materials in a lead-acid battery.
19. **(3 marks)** What is a hydrogen-oxygen fuel cell? State its overall reaction.
20. **(2 marks)** Define corrosion and distinguish dry from wet corrosion.

## 6. Practice set B — structured and long-answer questions

21. **(5 marks)** Explain the construction and working of a Daniell cell. Include half-reactions, overall reaction, electron direction and salt-bridge functions.
22. **(5 marks)** Explain standard electrode potential and the standard hydrogen electrode. Why is a reference electrode needed?
23. **(5 marks)** Derive or explain the Nernst equation and discuss the effect of concentration on cell potential.
24. **(5 marks)** A cell has standard reduction potentials \(+0.80\) V and \(-0.40\) V. Identify the cathode and anode and calculate standard EMF.
25. **(5 marks)** Explain the construction, working, advantages and limitations of a zinc-carbon dry cell.
26. **(5 marks)** Describe the discharge reactions of a lead-acid battery and explain why it is rechargeable.
27. **(5 marks)** Explain the principle and working of a hydrogen-oxygen fuel cell. Compare it with a conventional battery.
28. **(5 marks)** Explain dry and wet corrosion and classify the important forms of corrosion with examples.
29. **(5 marks)** Explain the hydrogen-evolution and oxygen-absorption mechanisms of electrochemical corrosion.
30. **(5 marks)** Explain differential aeration corrosion and the factors affecting corrosion rate.
31. **(5 marks)** Discuss galvanic corrosion and explain why the relative areas of anode and cathode matter.
32. **(6 marks)** Explain corrosion-control methods: coatings, material selection, cathodic protection, anodic protection and inhibitors.
33. **(5 marks)** Compare sacrificial-anode and impressed-current cathodic protection.
34. **(5 marks)** Explain galvanising and tinning. What happens if each coating is locally damaged?
35. **(5 marks)** Discuss the economic, structural, environmental and safety effects of corrosion.

---

## 7. Answer key and marking points

| Q | Expected answer / marking points |
|---|---|
| 1 | Oxidation = loss of electrons; reduction = gain of electrons. |
| 2 | Oxidising agent accepts electrons and is reduced; reducing agent donates electrons and is oxidised. |
| 3 | Anode: oxidation; cathode: reduction. These definitions never change. |
| 4 | Galvanic: spontaneous reaction produces electricity; electrolytic: external electrical energy drives a non-spontaneous reaction. |
| 5 | Potential of a half-cell measured relative to a reference electrode, conventionally SHE, under stated standard conditions. |
| 6 | \(0.000\) V by convention. |
| 7 | Completes ionic circuit, maintains electrical neutrality, reduces direct mixing of electrolytes. |
| 8 | \(Zn(s)|Zn^{2+}(aq)||Cu^{2+}(aq)|Cu(s)\). |
| 9 | \(E^\circ_{\rm cell}=E^\circ_{\rm cathode}-E^\circ_{\rm anode}\), both as reduction potentials. |
| 10 | \(\Delta G=-nFE_{\rm cell}\). |
| 11 | \(E=E^\circ-(0.0591/n)\log Q\) at 298 K; define \(n,Q\), potential and standard potential. |
| 12 | Activity of a pure solid or pure liquid is taken as 1. |
| 13 | SHE: Pt/H₂/acid, primary reference, 0 V; calomel: Hg/Hg₂Cl₂/KCl; Ag/AgCl: Ag/AgCl/chloride solution. |
| 14 | \(pH=-\log_{10}a_{H^+}\); concentration form is an approximation for dilute solutions. |
| 15 | Electrode response can drift; buffer calibration provides reliable readings. |
| 16 | Primary cell is not intended for recharging; secondary cell can be recharged by reversing its reaction. |
| 17 | Zinc container/anode, central carbon rod/current collector, cathode mix containing manganese dioxide and carbon, electrolyte paste; primary cell. |
| 18 | Negative plate: Pb; positive plate: PbO₂; electrolyte: H₂SO₄. |
| 19 | Electrochemical conversion of supplied hydrogen and oxygen; \(2H_2+O_2\rightarrow2H_2O\). |
| 20 | Metal deterioration by environment; dry corrosion is direct chemical reaction, wet corrosion involves electrochemical reactions in an electrolyte. |
| 21 | Labelled cell, correct half-reactions, overall reaction, electron flow and salt-bridge role. |
| 22 | Relative measurement, SHE construction/conditions/half-reaction and reason for reference. |
| 23 | Correct Nernst form, reaction quotient, electron number and concentration dependence. |
| 24 | More positive reduction potential is cathode; \(E^\circ_{\rm cell}=0.80-(-0.40)=1.20\) V. |
| 25 | Construction, depolariser/electrolyte roles, primary-cell operation and limitations. |
| 26 | Pb/PbO₂ plates, sulphuric acid, discharge to PbSO₄ at both plates, acid concentration decreases; charging reverses reaction. |
| 27 | Continuous supply of reactants, electrode reactions, overall water formation, comparison with stored-reactant battery. |
| 28 | Correct dry/wet distinction and descriptions/examples of major forms. |
| 29 | Correct anodic iron dissolution and cathodic reactions in acidic and neutral aerated media. |
| 30 | Lower-oxygen region commonly anodic; discuss metal and environmental factors. |
| 31 | Dissimilar-metal contact in electrolyte; active metal is anodic; small anode/large cathode can concentrate anodic current. |
| 32 | Explain principle and suitable application/limitation of each method. |
| 33 | Sacrificial method uses a more active attached metal; impressed-current method uses an external DC source and auxiliary anode. |
| 34 | Zinc gives barrier plus sacrificial action; tin is mainly a barrier and damaged tin can accelerate attack on exposed iron. |
| 35 | Metal loss, reduced strength, leakage/failure, contamination, repair/replacement cost and safety/environmental consequences. |

---

## 8. Reference electrodes — comparison

| Electrode | Main components | Key point |
|---|---|---|
| Standard hydrogen electrode (SHE) | Pt, hydrogen gas, acidic solution | Primary reference; assigned 0 V |
| Calomel electrode | Hg, Hg₂Cl₂ and KCl | Stable practical reference; contains mercury |
| Silver/silver chloride | Ag, AgCl and chloride solution | Common practical reference; no mercury |

**Exam caution:** Reference-electrode potentials depend on temperature and electrolyte concentration. Quote a numerical value only when the question specifies the relevant conditions or supplies the value.

---

## 9. Cells and batteries — comparison

| Feature | Zinc-carbon dry cell | Lead-acid battery | Hydrogen-oxygen fuel cell |
|---|---|---|---|
| Category | Primary | Secondary | Fuel cell |
| Reactants | Stored in cell | Stored in cell | Supplied continuously |
| Main electrode materials | Zinc and carbon-based cathode assembly | Pb and PbO₂ | Suitable catalytic electrodes |
| Electrolyte | Electrolyte paste | Sulphuric acid | Depends on fuel-cell design |
| Key feature | Convenient single-use cell | Rechargeable; about 2 V per cell | Operates while fuel and oxidant are supplied |
| Overall product | Depends on cell chemistry | PbSO₄ forms on discharge | Water for H₂/O₂ system |

### Lead-acid discharge reaction

Negative plate:

$$Pb+SO_4^{2-}\rightarrow PbSO_4+2e^-$$

Positive plate:

$$PbO_2+4H^++SO_4^{2-}+2e^-\rightarrow PbSO_4+2H_2O$$

Overall:

$$Pb+PbO_2+2H_2SO_4\rightarrow2PbSO_4+2H_2O$$

The acid concentration decreases during discharge. Charging drives the reaction in the reverse direction.

### Hydrogen-oxygen fuel cell

Overall reaction:

$$2H_2+O_2\rightarrow2H_2O$$

Exact half-reactions depend on whether the electrolyte is acidic or alkaline; state the electrolyte convention if writing them.

---

## 10. Corrosion — mechanisms and control

### 10.1 Hydrogen-evolution mechanism

Commonly discussed for acidic medium:

Anode:

$$Fe\rightarrow Fe^{2+}+2e^-$$

Cathode:

$$2H^++2e^-\rightarrow H_2$$

Overall:

$$Fe+2H^+\rightarrow Fe^{2+}+H_2$$

### 10.2 Oxygen-absorption mechanism

Commonly discussed for neutral or alkaline aerated water:

Anode:

$$Fe\rightarrow Fe^{2+}+2e^-$$

Cathode:

$$O_2+2H_2O+4e^-\rightarrow4OH^-$$

Then:

$$Fe^{2+}+2OH^-\rightarrow Fe(OH)_2$$

Further oxidation and hydration produce rust compounds.

### 10.3 Important corrosion forms

- **Uniform:** broad surface corrodes at roughly similar rate.
- **Galvanic:** dissimilar metals electrically connected in electrolyte; more active metal is anodic.
- **Pitting:** localised cavities or pits.
- **Crevice:** localised attack in narrow gaps or beneath deposits.
- **Intergranular:** preferential attack along grain boundaries.
- **Stress-corrosion cracking:** combined influence of tensile stress and a specific corrosive environment.

### 10.4 Corrosion-control comparison

| Method | Principle | Example |
|---|---|---|
| Barrier coating | Separates metal from environment | Paint, polymer coating |
| Galvanising | Zinc barrier and sacrificial action | Zinc-coated steel |
| Sacrificial-anode protection | More active attached metal corrodes preferentially | Selected pipelines, marine structures |
| Impressed-current protection | External DC keeps structure cathodic | Large tanks and pipelines |
| Anodic protection | Maintains metal in passive region | Suitable industrial systems |
| Inhibitors | Slow anodic/cathodic reactions | Compatible cooling-water treatment |
| Material/design selection | Avoids unsuitable materials and liquid traps | Corrosion-resistant alloy, drainage |

---

## 11. Mini mock test — Unit IV

**Suggested practice time:** 60 minutes · **Total:** 30 marks. Original practice, not a verified PYQ or official paper pattern.

### Section A — short answers (3 × 2 = 6 marks)

1. Define anode and cathode.
2. State two functions of a salt bridge.
3. Define pH.

### Section B — structured answers (3 × 4 = 12 marks)

4. Calculate standard cell EMF when cathode and anode reduction potentials are \(+0.50\) V and \(-0.25\) V.
5. Explain the Nernst equation and define the reaction quotient.
6. Compare dry and wet corrosion; give one example of each.

### Section C — long answers (2 × 6 = 12 marks)

7. Explain the construction and working of a lead-acid battery, including its discharge reaction.
8. Explain electrochemical corrosion of iron and discuss four corrosion-control methods.

### Mock test marking outline

1. Oxidation at anode; reduction at cathode.
2. Ionic circuit and electrical neutrality; reduced direct mixing.
3. Negative logarithm of hydrogen-ion activity.
4. \(E^\circ_{\rm cell}=0.50-(-0.25)=0.75\) V.
5. Correct equation at 298 K, meaning of \(Q\), activities and \(n\).
6. Chemical reaction with dry gases vs electrochemical reactions in electrolyte.
7. Pb/PbO₂ plates, H₂SO₄, discharge reaction and rechargeability.
8. Correct anodic/cathodic reactions plus four suitable methods and their principles.

---

## 12. Common mistakes to avoid

1. Defining anode as negative in every cell; anode is always where oxidation occurs.
2. Defining cathode as positive in every cell; reduction always occurs at the cathode.
3. Reversing the EMF subtraction when using tabulated reduction potentials.
4. Multiplying an electrode potential by a coefficient when balancing electrons.
5. Forgetting to balance the overall reaction before writing \(Q\).
6. Including pure solids or pure liquids in the reaction quotient.
7. Using the 298 K Nernst constant at a different temperature without justification.
8. Treating pH as exactly \(-\log[H^+]\) in all non-ideal solutions; the rigorous definition uses activity.
9. Confusing the salt bridge's ionic conduction with electron flow through the wire.
10. Calling the lead-acid battery a primary cell.
11. Describing a fuel cell as a sealed battery with all reactants stored inside.
12. Assuming every oxide film protects a metal.
13. Confusing galvanic corrosion with general uniform corrosion.
14. Forgetting that metal dissolution occurs at the anodic region.
15. Claiming that tin protects exposed iron sacrificially; zinc is the more active sacrificial coating in galvanising.
16. Treating cathodic and anodic protection as interchangeable.
17. Giving a reference-electrode potential without specifying the conditions when they matter.

## 13. Self-assessment tracker

| Skill | Not started | Learning | Can answer standard | Can solve/application |
|---|---:|---:|---:|---:|
| Redox and agents | [ ] | [ ] | [ ] | [ ] |
| Anode/cathode and cell types | [ ] | [ ] | [ ] | [ ] |
| Electrode potential and SHE | [ ] | [ ] | [ ] | [ ] |
| Daniell cell and salt bridge | [ ] | [ ] | [ ] | [ ] |
| Cell EMF and Gibbs energy | [ ] | [ ] | [ ] | [ ] |
| Nernst equation numericals | [ ] | [ ] | [ ] | [ ] |
| Reference electrodes | [ ] | [ ] | [ ] | [ ] |
| pH and pH measurement | [ ] | [ ] | [ ] | [ ] |
| Dry cell, lead-acid and fuel cell | [ ] | [ ] | [ ] | [ ] |
| Corrosion types and effects | [ ] | [ ] | [ ] | [ ] |
| Electrochemical corrosion mechanisms | [ ] | [ ] | [ ] | [ ] |
| Corrosion prevention methods | [ ] | [ ] | [ ] | [ ] |

**Completion target:** solve EMF/Nernst/pH numericals with correct signs and units, explain the three cell types, reproduce the corrosion half-reactions, and compare corrosion-control methods without notes.
