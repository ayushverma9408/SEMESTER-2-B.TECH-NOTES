# EE11002 — Unit III Question Bank: Measuring Instruments

**Course:** Electrical and Electronics Science  
**Unit:** III — Measuring Instruments  
**Source mapping:** Lessons 12–14 in the EE11002 subject notes.  
**Question provenance:** Original practice questions written for revision. They are not represented as verified PYQs or exact textbook exercises.

## 1. Syllabus checklist

- [ ] Ammeter and voltmeter: purpose, ideal/practical resistance and connection principles
- [ ] PMMC and moving-iron instruments: operating principle, uses and limitations
- [ ] Ammeter range extension using a shunt
- [ ] Voltmeter range extension using a series multiplier
- [ ] Wattmeter: current coil, pressure/voltage coil and real-power measurement
- [ ] Energy meter: accumulated energy, kWh and meter types
- [ ] Grounding and protective earthing
- [ ] Neutral versus protective earth
- [ ] Fuse, MCB, RCD/RCCB and RCBO: functions and distinctions

## 2. Formula and concept sheet

### A. Ammeter and voltmeter

| Feature | Ammeter | Voltmeter |
|---|---|---|
| Measures | Current | Potential difference |
| Ideal resistance | \(0\,\Omega\) | Infinite |
| Practical resistance | Very low | Very high |
| Circuit connection principle | Series | Parallel |
| Range extension | Shunt in parallel with movement | Multiplier in series with movement |

A low-resistance ammeter minimizes the voltage drop it introduces. A high-resistance voltmeter minimizes the current it draws.

**Instrument movement:**
- PMMC: torque on a current-carrying coil in a permanent magnetic field; uniform scale; basic form is for DC.
- Moving-iron: magnetic effect moves a soft-iron element; can measure AC and DC; scale is generally non-uniform.

### B. Range extension

For meter movement resistance \(R_m\) and full-scale movement current \(I_m\):

**Ammeter shunt** for desired full-scale current \(I\):

\[
I_mR_m=(I-I_m)R_{sh}
\]

\[
\boxed{R_{sh}=\frac{I_mR_m}{I-I_m}}
\]

**Voltmeter multiplier** for desired full-scale voltage \(V\):

\[
V=I_m(R_m+R_s)
\]

\[
\boxed{R_s=\frac{V}{I_m}-R_m}
\]

### C. Wattmeter and energy meter

For sinusoidal single-phase AC:

\[
\boxed{P=VI\cos\phi}
\]

Here \(V,I\) are RMS values; \(P\) is real power in watts.

- Current coil (CC): low resistance; associated with load current.
- Pressure/voltage coil (PC): high resistance; associated with load voltage.
- Wattmeter measures real power.
- Energy meter measures accumulated energy.

\[
E=Pt
\]

\[
E(\mathrm{kWh})=P(\mathrm{kW})t(\mathrm h)
\]

\[
\boxed{1\mathrm{\ kWh}=3.6\times10^6\mathrm{\ J}}
\]

### D. Earthing and protection concepts

- Circuit ground: a chosen voltage reference; it is not necessarily physical earth.
- Neutral: a circuit conductor that can carry normal load current.
- Protective earth (PE): a safety conductor for exposed conductive parts; it is not intended to carry normal load current.
- Fuse and MCB: overcurrent protection.
- RCD/RCCB: residual-current imbalance protection.
- RCBO: combines residual-current and overcurrent protection.

Terminology and installation arrangements vary by standard and supply system. This bank covers concepts, not installation instructions.

---

## 3. Worked examples

### Example 1 — Shunt resistance

A meter movement has \(R_m=20\,\Omega\) and full-scale current \(I_m=2\) mA. Find the shunt resistance for a 2 A ammeter range.

\[
R_{sh}=\frac{I_mR_m}{I-I_m}
=\frac{0.002(20)}{2-0.002}
\]

\[
R_{sh}=\frac{0.04}{1.998}\approx0.02002\,\Omega
\]

**Answer:** \(R_{sh}\approx0.0200\,\Omega\).

### Example 2 — Voltmeter multiplier

A movement has \(R_m=100\,\Omega\), \(I_m=1\) mA. Find the series resistance needed for a 20 V range.

\[
R_s=\frac{20}{0.001}-100=19900\,\Omega
\]

**Answer:** \(R_s=19.9\,\mathrm{k}\Omega\).

### Example 3 — Wattmeter reading

A single-phase load takes 6 A from a 230 V RMS supply at 0.75 power factor.

\[
P=VI\cos\phi=230(6)(0.75)=1035\text{ W}
\]

**Answer:** \(P=1.035\) kW.

### Example 4 — Energy consumption

A 1.8 kW appliance operates for 4.5 hours.

\[
E=Pt=1.8(4.5)=8.1\text{ kWh}
\]

\[
E=8.1(3.6\times10^6)=29.16\text{ MJ}
\]

**Answer:** \(8.1\) kWh or \(29.16\) MJ.

### Example 5 — Electricity energy charge

A meter records 240 kWh. If the energy charge is ₹5.50 per kWh, calculate the energy charge only.

\[
\text{Charge}=240(5.50)=\text{₹}1320
\]

**Answer:** ₹1,320, excluding fixed charges, taxes and other bill components.

### Example 6 — Identify the instrument

A measurement instrument has a current coil associated with load current and a pressure coil associated with load voltage. What does it measure?

**Answer:** A wattmeter measures real electrical power. For sinusoidal single-phase AC, \(P=VI\cos\phi\).

### Example 7 — Unit conversion

Convert \(3.2\) kWh into joules.

\[
3.2(3.6\times10^6)=11.52\times10^6\text{ J}
\]

**Answer:** \(1.152\times10^7\) J or \(11.52\) MJ.

### Example 8 — Compare instrument resistance

Why should a voltmeter have high resistance while an ammeter has low resistance?

**Answer:** A voltmeter is connected across a component and should draw negligible current. An ammeter is in series with a branch and should introduce negligible voltage drop.

---

## 4. Original practice question bank

### A. Short-answer questions

1. Define an ammeter and state its unit.
2. Define a voltmeter and state its unit.
3. Why is an ideal ammeter assigned zero resistance?
4. Why is an ideal voltmeter assigned infinite resistance?
5. State the circuit connection principle for an ammeter and a voltmeter.
6. What is instrument loading?
7. Explain the operating principle of a PMMC instrument.
8. Why does a basic PMMC instrument measure DC rather than ordinary AC directly?
9. State two features of a moving-iron instrument.
10. What is a shunt resistance?
11. What is a multiplier resistance?
12. What does a wattmeter measure?
13. Name the two main coils of a traditional electrodynamometer wattmeter.
14. State the function associated with the current coil and pressure coil.
15. Distinguish power from energy.
16. Define one kilowatt-hour.
17. Name two types of energy meter.
18. Distinguish circuit ground from protective earthing.
19. Distinguish neutral from protective earth.
20. State the function of a fuse and an MCB.
21. What does an RCD/RCCB detect?
22. How does an RCBO differ from a basic RCCB?
23. Why should protective earth not be treated as a normal current-carrying conductor?
24. Give two reasons why instrument ratings and calibration matter.

### B. Numerical questions

25. A meter movement has \(R_m=10\,\Omega\), \(I_m=1\) mA. Find the shunt for a 0.5 A range.
26. A movement has \(R_m=50\,\Omega\), \(I_m=2\) mA. Find the series multiplier for a 25 V range.
27. A meter movement has \(R_m=200\,\Omega\), \(I_m=0.5\) mA. Find the shunt for a 1 A range.
28. A movement has \(R_m=80\,\Omega\), \(I_m=1\) mA. Find the series resistance for a 50 V range.
29. A load takes 8 A at 220 V and 0.9 lagging power factor. Find real power.
30. A load takes 4 A at 240 V and 0.5 power factor. Find real power.
31. A 2.5 kW appliance operates for 6 hours. Find energy in kWh and MJ.
32. A 750 W device operates for 8 hours. Find energy in kWh.
33. Convert 4.2 kWh into joules.
34. A consumer uses 185 kWh at an energy rate of ₹6.20/kWh. Find the energy charge only.
35. A 1.2 kW load runs for 3.5 hours each day for 10 days. Find total energy in kWh.
36. A wattmeter indicates 1.38 kW for a load supplied at 230 V, 6 A. Calculate the power factor, assuming sinusoidal single-phase conditions.

---

## 5. Detailed answer key

### A. Conceptual answers

1. An ammeter measures electric current; unit: ampere (A).
2. A voltmeter measures potential difference; unit: volt (V).
3. Zero resistance minimizes the voltage drop and disturbance introduced in the measured branch.
4. Infinite resistance means it draws no current in the ideal model, minimizing loading.
5. Ammeter: series; voltmeter: parallel.
6. Instrument loading is the change in the original circuit condition caused by connecting a measuring instrument.
7. A current-carrying coil experiences torque in a permanent magnetic field, causing pointer deflection.
8. In a basic PMMC movement, current reversal reverses torque; the average torque over an AC cycle is zero.
9. Moving-iron instruments can measure AC and DC; their scale is generally non-uniform.
10. A low resistance connected in parallel with a meter movement to divert current and extend the ammeter range.
11. A high resistance in series with a meter movement to extend the voltmeter range.
12. Real electrical power.
13. Current coil and pressure (voltage) coil.
14. The current coil is associated with load current; the pressure coil is associated with load voltage.
15. Power is the rate of energy transfer; energy is the accumulated amount transferred over time.
16. One kilowatt-hour is the energy used by a 1 kW load operating for one hour.
17. Induction-type and electronic/digital meters; smart meters are digital meters with communication features.
18. Circuit ground is a voltage reference node; protective earthing connects exposed conductive parts to a safety earthing system.
19. Neutral may carry normal load current; protective earth is a fault-protection path and should not carry normal load current in a correctly functioning installation.
20. Both provide overcurrent protection: a fuse opens by melting; an MCB trips through its protective mechanism.
21. Residual-current imbalance between outgoing and returning conductors.
22. An RCBO combines residual-current and overcurrent protection; a basic RCCB does not necessarily provide overcurrent protection.
23. Protective earth is intended to provide a safety path under fault conditions, not to serve as the normal load-current return.
24. Ratings help prevent operation outside the instrument's specified limits; calibration supports measurement accuracy and traceability.

### B. Numerical answers

25. \(R_{sh}=0.001(10)/(0.5-0.001)=0.02004\,\Omega\).
26. \(R_s=25/0.002-50=12450\,\Omega=12.45\,\mathrm{k}\Omega\).
27. \(R_{sh}=0.0005(200)/(1-0.0005)=0.10005\,\Omega\).
28. \(R_s=50/0.001-80=49920\,\Omega=49.92\,\mathrm{k}\Omega\).
29. \(P=220(8)(0.9)=1584\) W \(=1.584\) kW.
30. \(P=240(4)(0.5)=480\) W.
31. \(E=2.5(6)=15\) kWh \(=54\) MJ.
32. \(E=0.75(8)=6\) kWh.
33. \(E=4.2(3.6\times10^6)=15.12\times10^6\) J \(=15.12\) MJ.
34. Charge \(=185(6.20)=\text{₹}1147\), energy component only.
35. \(E=1.2(3.5)(10)=42\) kWh.
36. \(P=1380\) W; \(VI=230(6)=1380\) VA; \(\mathrm{PF}=P/(VI)=1.0\).

---

## 6. 50-mark mock examination

**Suggested time:** 90 minutes  
**Total:** 50 marks  
**Provenance:** Original mock paper, not a verified past paper.

### Section A — Short answers (10 × 2 = 20 marks)

1. State the ideal resistance of an ammeter and a voltmeter. (2)
2. Why is an ammeter connected in series? (2)
3. State one difference between PMMC and moving-iron instruments. (2)
4. What is the purpose of a shunt in an ammeter? (2)
5. What is the purpose of a multiplier in a voltmeter? (2)
6. Name the two coils of a traditional wattmeter. (2)
7. Define one kWh in joules. (2)
8. Distinguish a wattmeter from an energy meter. (2)
9. Distinguish circuit ground from protective earth. (2)
10. State one difference between an RCCB and an RCBO. (2)

### Section B — Problems and explanations (3 × 10 = 30 marks)

11. A meter movement has resistance \(R_m=25\,\Omega\) and full-scale current \(I_m=2\) mA.
   - (a) Calculate the shunt needed for a 1 A ammeter range. (5)
   - (b) Calculate the series multiplier needed for a 50 V voltmeter range. (5)

12. A single-phase load takes \(7\) A from a \(230\) V RMS supply at \(0.8\) lagging power factor.
   - (a) Calculate real power. (3)
   - (b) State what a wattmeter measures and identify the role of its two coils. (4)
   - (c) State the difference between real power and energy. (3)

13. A premises' energy meter records \(325\) kWh over a billing period. The energy rate is ₹5.80 per kWh.
   - (a) Calculate the energy charge only. (3)
   - (b) Convert the recorded energy into joules. (3)
   - (c) Explain the distinct roles of neutral and protective earth. (4)

### Mock answer outline

**Q1.** Ammeter: \(0\,\Omega\); voltmeter: infinite resistance.

**Q2.** The branch current must pass through the ammeter.

**Q3.** PMMC basic movement is for DC and has a uniform scale; moving-iron can measure AC and DC and usually has a non-uniform scale.

**Q4.** It diverts most of the current around the meter movement, extending current range.

**Q5.** It is connected in series with the movement to extend voltage range.

**Q6.** Current coil and pressure/voltage coil.

**Q7.** \(1\) kWh \(=3.6\times10^6\) J.

**Q8.** Wattmeter measures power; energy meter accumulates energy over time.

**Q9.** Circuit ground is a reference node; protective earth is a safety connection for exposed conductive parts.

**Q10.** RCCB detects residual-current imbalance; RCBO combines residual-current and overcurrent protection.

**Q11(a).**

\[
R_{sh}=\frac{0.002(25)}{1-0.002}
=\frac{0.05}{0.998}\approx0.05010\,\Omega
\]

**Q11(b).**

\[
R_s=\frac{50}{0.002}-25=24975\,\Omega=24.975\,\mathrm{k}\Omega
\]

**Q12(a).**

\[
P=VI\cos\phi=230(7)(0.8)=1288\text{ W}
\]

**Q12(b).** A wattmeter measures real power. Its current coil is associated with load current; its pressure coil is associated with load voltage.

**Q12(c).** Power is the rate of energy transfer and is measured in watts; energy is accumulated power over time and is measured in joules or kWh.

**Q13(a).**

\[
\text{Energy charge}=325(5.80)=\text{₹}1885
\]

**Q13(b).**

\[
E=325(3.6\times10^6)=1.17\times10^9\text{ J}
\]

**Q13(c).** Neutral is part of the normal circuit and may carry load current. Protective earth is a safety path for fault conditions and should not carry normal load current in a correctly functioning installation. They must not be casually interchanged.

---

## 7. Common mistakes

- [ ] Confusing instrument connection principles: ammeter series, voltmeter parallel.
- [ ] Reversing the ideal resistance properties of ammeter and voltmeter.
- [ ] Forgetting that a shunt is parallel to the movement.
- [ ] Forgetting that a voltmeter multiplier is in series with the movement.
- [ ] Using total desired current incorrectly in the shunt formula.
- [ ] Omitting meter movement resistance from the multiplier calculation.
- [ ] Confusing watt (power) with watt-hour (energy).
- [ ] Using \(P=VI\) for AC without accounting for power factor where applicable.
- [ ] Forgetting \(1\text{ kWh}=3.6\times10^6\text{ J}\).
- [ ] Treating circuit ground as automatically identical to physical earth.
- [ ] Treating neutral and protective earth as interchangeable.
- [ ] Claiming an RCCB necessarily provides overcurrent protection.

## 8. Readiness tracker

| Topic | Not started | Practising | Exam-ready |
|---|:---:|:---:|:---:|
| Ammeter and voltmeter principles | [ ] | [ ] | [ ] |
| PMMC and moving-iron instruments | [ ] | [ ] | [ ] |
| Shunt calculations | [ ] | [ ] | [ ] |
| Multiplier calculations | [ ] | [ ] | [ ] |
| Wattmeter principle and coils | [ ] | [ ] | [ ] |
| Energy meter and kWh calculations | [ ] | [ ] | [ ] |
| Grounding and protective earthing | [ ] | [ ] | [ ] |
| Neutral versus protective earth | [ ] | [ ] | [ ] |
| Fuse, MCB, RCCB and RCBO | [ ] | [ ] | [ ] |
| Timed 50-mark mock | [ ] | [ ] | [ ] |

**Suggested mastery test:** Answer all 24 conceptual questions without notes, solve the 12 numerical problems with units, and attempt the mock in 90 minutes. Record errors by concept, formula selection, arithmetic and units.

**Safety boundary:** This is a theory and exam-preparation resource. It does not provide wiring, installation, testing or repair instructions. Electrical installations and practical measurements must be handled by qualified personnel or performed only under approved, supervised laboratory procedures.
