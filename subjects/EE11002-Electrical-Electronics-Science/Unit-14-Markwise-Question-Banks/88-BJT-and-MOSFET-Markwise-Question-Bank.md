# Lesson 88 — BJT and MOSFET — Markwise Question Bank

**Subject:** EE11002 — Electrical and Electronics Science  
**Purpose:** Practice questions arranged by typical mark allocation. Mark values are practice guidance, not a prediction of the actual examination paper.

## Question bank with model answers

### 1. [1 mark] Write the BJT current relation.

IE=IC+IB.

### 2. [1 mark] What does MOSFET stand for?

Metal-Oxide-Semiconductor Field-Effect Transistor.

### 3. [2 marks] Differentiate BJT and MOSFET.

A BJT is a bipolar device whose collector current is controlled by base drive in its active region. A MOSFET is a field-effect device controlled primarily by gate-to-source voltage.

### 4. [2 marks] What is BJT saturation?

The strongly-on switching region in which both base-emitter and base-collector junctions are forward biased for a typical NPN transistor.

### 5. [5 marks] Explain the three operating regions of a typical NPN BJT.

Cutoff: base-emitter is not forward biased and collector current is very small. Active: base-emitter forward biased and base-collector reverse biased; used for amplification. Saturation: both junctions forward biased; used as an ON state in switching.

### 6. [5 marks] Explain enhancement NMOS regions.

Cutoff when VGS≤Vth. For VGS>Vth, triode/linear operation occurs when VDS<VGS−Vth; saturation occurs when VDS≥VGS−Vth in the basic long-channel model.

### 7. [10 marks] A fixed-bias NPN transistor has VCC=12 V, RB=560 kΩ, RC=2 kΩ, VBE=0.7 V and β=100. Emitter is grounded. Estimate IB, then test the active-region assumption using VCE.

IB=(12−0.7)/560 kΩ=20.18 μA. Active-region estimate IC=βIB=2.018 mA. VCE=12−(2.018 mA)(2 kΩ)=7.964 V. This is well above a typical saturation voltage, so the active-region estimate is self-consistent for this simplified model.

### 8. [10 marks] An enhancement NMOS has Vth=2 V, VGS=5 V and VDS=1 V. Identify its operating region. Repeat for VDS=4 V.

Overdrive VGS−Vth=3 V. At VDS=1 V, 1<3, so it is in triode/linear region. At VDS=4 V, 4≥3, so it is in saturation in the basic long-channel region model.

## Exam-writing checklist

- [ ] For 1-mark questions, give the exact definition, unit or formula.
- [ ] For 2-mark questions, make two distinct, relevant points.
- [ ] For 5-mark questions, include a labelled diagram or derivation when appropriate.
- [ ] For 10-mark numericals, write given data, formula, substitution, units and a final reasonableness check.
- [ ] State assumptions such as ideal components, balanced load, RMS values or active-region operation.

## Independent attempt

Cover the model answers and solve each question on paper first. Award marks for correct method and reasoning, not only the final number.
