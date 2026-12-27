# EE12002 — Electrical and Electronics Science Laboratory Viva Question Bank

**Semester:** II · **L-T-P-C:** 0-0-2-1  
**Coverage:** All nine experiments in the NIT Silchar EE12002 laboratory syllabus.

> This is an educational revision resource, not an official question paper or wiring manual. Circuit work involving mains AC, three-phase supplies, or powered equipment must take place only in the supervised laboratory using the instructor-approved circuit and safety procedure. Never infer connection details or component ratings from a viva answer.

## How to prepare
- Answer each question aloud in 20–40 seconds before reading the model answer.
- For numerical or derivation questions, state assumptions and units.
- For circuit questions, explain the principle; use the actual trainer diagram for physical connections.
- A result should be supported by readings, not invented observations.

---

# Experiment 1 — Thevenin’s and Norton’s Theorems

**1. What does Thevenin’s theorem state?**  
Any linear bilateral two-terminal network can be represented, as seen from its terminals, by an equivalent ideal voltage source (V_{th}) in series with an equivalent resistance (R_{th}).

**2. What does Norton’s theorem state?**  
The same kind of network can be represented by an ideal current source (I_N) in parallel with an equivalent resistance (R_N).

**3. What is Thevenin voltage?**  
It is the open-circuit voltage measured across the output terminals.

**4. What is Norton current?**  
It is the short-circuit current between the output terminals, considered as a theoretical network quantity. Practical short-circuit testing must not be improvised.

**5. What is the relation between Thevenin and Norton equivalents?**  
(V_{th}=I_N R_{th}), and (R_{th}=R_N), for the same terminal pair and linear network.

**6. How is equivalent resistance found when only independent sources are present?**  
Deactivate independent voltage sources by replacing ideal ones with shorts, and independent current sources by opens; then find the resistance looking into the terminals.

**7. Why are dependent sources not turned off?**  
Their values depend on circuit variables and they are part of the network's behavior. They must remain active; a test-source method is commonly used to find equivalent resistance.

**8. Does a practical load change the Thevenin equivalent?**  
No. The equivalent is a property of the original network as seen at the chosen terminals. Changing the load changes the resulting load current and voltage, not the equivalent parameters.

**9. How are load current and load voltage calculated using Thevenin’s equivalent?**  
For a resistive load (R_L), (I_L=V_{th}/(R_{th}+R_L)), and (V_L=I_LR_L).

**10. What is the maximum-power-transfer condition for a DC resistive network?**  
Maximum load power occurs when (R_L=R_{th}). The theorem assumes a linear source network and a resistive load.

**11. What is the difference between an actual circuit and its Thevenin equivalent?**  
Their internal structures differ, but their voltage-current behavior at the selected pair of terminals is identical for the external load.

**12. Can Thevenin’s theorem be applied to nonlinear networks without qualification?**  
No. The standard theorem applies to linear networks. A nonlinear circuit may only be approximated locally under suitable small-signal conditions.

---

# Experiment 2 — Superposition Theorem

**13. State the superposition theorem.**  
In a linear circuit containing multiple independent sources, the voltage or current in any element equals the algebraic sum of the contributions from each independent source acting alone, with the other independent sources deactivated.

**14. What does “acting alone” mean?**  
Consider one independent source at a time while replacing the other independent ideal voltage sources by shorts and independent ideal current sources by opens.

**15. Why are dependent sources kept active?**  
They are controlled by circuit variables and are not independent excitations; deactivating them would change the circuit model.

**16. Why must voltage and current contributions be added algebraically?**  
Each contribution has a direction or polarity. Contributions in opposite directions must carry opposite signs.

**17. Can superposition be applied directly to power?**  
No. Power is nonlinear in voltage and current, such as (P=I^2R). First find the total voltage or current, then calculate power.

**18. Does superposition work for nonlinear circuits?**  
Not in general. It relies on linearity: additivity and homogeneity.

**19. What is the difference between superposition and source transformation?**  
Superposition separates the effects of independent sources; source transformation replaces a voltage-source/resistance form with an equivalent current-source/resistance form, or vice versa.

**20. If one source contributes +2 A and another contributes −0.5 A in the chosen reference direction, what is the total current?**  
(2-0.5=1.5) A in the reference direction.

**21. Why may the measured and calculated results differ slightly?**  
Component tolerances, meter loading, source variation, wiring/contact resistance and reading uncertainty can cause differences.

**22. What is meter loading?**  
A measuring instrument can alter the circuit because it has finite input resistance or impedance. A voltmeter should have high input resistance; an ammeter should have low resistance.

**23. What happens to an ideal voltage source when deactivated for superposition?**  
It is replaced by a short circuit, because its voltage is set to zero.

**24. What happens to an ideal current source when deactivated?**  
It is replaced by an open circuit, because its current is set to zero.

---

# Experiment 3 — Single-Phase AC Power by the Three-Ammeter Method

**25. What is real (active) power in an AC circuit?**  
The average rate at which electrical energy is transferred to the load. For sinusoidal steady state, (P=VIcosphi), using RMS voltage and current.

**26. What is power factor?**  
The ratio of real power to apparent power. For sinusoidal conditions, power factor (=cosphi), where (phi) is the phase angle between voltage and current.

**27. What are RMS values?**  
RMS values are the equivalent DC values that would produce the same average heating effect in a resistor.

**28. What is the three-ammeter method based on?**  
It uses the phasor relationship among the total current, the current through a known non-inductive resistance, and the load current to infer the phase angle and power.

**29. What is the standard power expression for the three-ammeter method?**  
For the standard arrangement with a non-inductive resistor (R), and RMS readings (I), (I_R), and (I_L):  
(P=\frac{R}{2}(I^2-I_R^2-I_L^2)).

**30. What does the non-inductive resistor provide?**  
A known branch whose current is in phase with the applied voltage, forming a reference for the phasor calculation.

**31. What is apparent power?**  
(S=VI), measured in volt-amperes (VA), for single-phase RMS quantities.

**32. What is reactive power?**  
For sinusoidal conditions, (Q=VI\sin\phi), measured in var. It represents the oscillatory exchange of energy with reactive elements.

**33. What is the unit of real power?**  
Watt (W).

**34. What is the difference between lagging and leading power factor?**  
For an inductive load, current lags voltage; for a capacitive load, current leads voltage.

**35. Why must all three current readings be RMS values under the same operating conditions?**  
The phasor and power relations assume comparable steady-state quantities. Mixing peak, average and RMS values invalidates the calculation.

**36. What is one important limitation of the method?**  
The derivation assumes a suitable non-inductive standard resistor and sinusoidal steady-state conditions. Instrument phase errors and non-sinusoidal waveforms can affect accuracy.

---

# Experiment 4 — Three-Phase Power with Star and Delta Loads

**37. What is a three-phase system?**  
A system with three sinusoidal phase quantities of the same frequency and usually equal magnitude, separated in phase by 120 electrical degrees.

**38. What is a balanced three-phase load?**  
A load whose three phase impedances are equal in magnitude and phase angle.

**39. State the line-phase relations for a balanced star (Y) connection.**  
(V_L=\sqrt3 V_{ph}) and (I_L=I_{ph}).

**40. State the line-phase relations for a balanced delta (Δ) connection.**  
(V_L=V_{ph}) and (I_L=\sqrt3 I_{ph}).

**41. What is the total active power of a balanced three-phase load?**  
(P=\sqrt3 V_L I_L\cos\phi), using RMS line voltage and line current.

**42. What is the total apparent power of a balanced three-phase load?**  
(S=\sqrt3 V_L I_L), in VA.

**43. What is the total reactive power of a balanced three-phase load?**  
(Q=\sqrt3 V_L I_L\sin\phi), in var.

**44. What is the phase sequence?**  
The order in which the three phase voltages reach corresponding positive peaks, such as R-Y-B. It matters for the direction of rotating magnetic fields in three-phase machines.

**45. What is a neutral wire used for in a star system?**  
It provides a common point and can carry the imbalance current in an unbalanced four-wire system. In a perfectly balanced system, neutral current is zero.

**46. Can the balanced power formula be used blindly for an unbalanced load?**  
No. Use the appropriate phase-by-phase or measurement method for the actual load configuration.

**47. What is the difference between line voltage and phase voltage?**  
Line voltage is measured between two line conductors; phase voltage is across one phase element or from line to neutral in a star system.

**48. Why is three-phase power widely used?**  
It can transmit power efficiently and provides nearly constant total instantaneous power for balanced sinusoidal loads.

---

# Experiment 5 — Components and Measuring Instruments

**49. What is the function of a resistor?**  
It opposes current and dissipates electrical energy, usually as heat.

**50. What is the function of a capacitor?**  
It stores energy in an electric field and opposes changes in voltage.

**51. What is the function of an inductor?**  
It stores energy in a magnetic field and opposes changes in current.

**52. What is the SI unit of resistance, capacitance and inductance?**  
Ohm (Ω), farad (F), and henry (H), respectively.

**53. What is the purpose of a multimeter?**  
It measures quantities such as voltage, current and resistance, subject to the meter's selected function, range and ratings.

**54. How should an ideal voltmeter be connected conceptually?**  
In parallel with the element whose potential difference is being measured. An ideal voltmeter has infinite input resistance.

**55. How should an ideal ammeter be connected conceptually?**  
In series with the branch current being measured. An ideal ammeter has zero resistance. Never connect an ammeter directly across a voltage source.

**56. What is the purpose of an oscilloscope?**  
It displays voltage as a function of time and can be used to examine amplitude, period, frequency, phase and waveform shape.

**57. How is frequency obtained from the time period?**  
(f=1/T), where (T) is the time for one complete cycle.

**58. What is the peak-to-peak voltage?**  
The difference between the maximum and minimum waveform values: (V_{pp}=V_{max}-V_{min}).

**59. For a zero-offset sinusoid, how are peak and RMS voltage related?**  
(V_{rms}=V_p/\sqrt2), or (V_p=\sqrt2 V_{rms}).

**60. What is instrument resolution?**  
The smallest change in the measured quantity that an instrument can distinguish or display.

**61. What is accuracy versus precision?**  
Accuracy describes closeness to the true or accepted value; precision describes agreement among repeated measurements.

**62. What is probe compensation in an oscilloscope?**  
It adjusts a compensated probe to work correctly with the oscilloscope input capacitance, helping preserve waveform shape. Follow the equipment manual.

---

# Experiment 6 — Positive/Negative Clippers and Clampers

**63. What is a clipper circuit?**  
A nonlinear circuit that limits or removes a selected portion of an input waveform without necessarily shifting the entire waveform's reference level.

**64. What is a clamper circuit?**  
A circuit that adds a DC level to a waveform, shifting it upward or downward while ideally preserving its peak-to-peak value.

**65. What is the main difference between clipping and clamping?**  
Clipping changes the waveform's selected extreme; clamping shifts the waveform's DC level.

**66. What is a positive clipper?**  
A clipper configured to limit the positive portion of an input waveform. The exact polarity depends on circuit topology and diode orientation.

**67. What is a negative clipper?**  
A clipper configured to limit the negative portion of an input waveform.

**68. What is a biased clipper?**  
A clipper that uses a DC reference so the clipping level is set at a value other than the simple diode threshold around zero.

**69. What is the role of a diode in a clipper?**  
Its direction-dependent conduction determines which part of the waveform is limited.

**70. What is the role of the capacitor in a clamper?**  
It stores charge and provides the voltage shift that establishes the waveform's DC level.

**71. Why is a large RC time constant commonly desirable in a clamper?**  
If (RC\gg T), where (T) is the signal period, the capacitor voltage changes relatively little during a cycle, helping maintain the clamp level.

**72. Does an ideal clamper change peak-to-peak amplitude?**  
Ideally, no; it shifts the DC level. Real circuits may show some tilt or amplitude change due to non-ideal components and loading.

**73. What factors affect the clipping level in a practical circuit?**  
Diode forward characteristics, bias/reference voltage, load and circuit topology.

**74. Why are observed waveforms compared with theoretical waveforms?**  
To identify non-ideal diode drops, loading, component tolerances, source limitations and measurement effects.

---

# Experiment 7 — PN-Junction and Zener-Diode V–I Characteristics

**75. What is a PN junction?**  
The interface formed when p-type and n-type semiconductor regions are joined.

**76. What is the depletion region?**  
A region near the junction depleted of mobile charge carriers, containing fixed ionized donor and acceptor ions.

**77. What is forward bias?**  
The p-side is at a higher potential than the n-side, reducing the junction barrier and allowing substantial current once the forward conduction region is reached.

**78. What is reverse bias?**  
The p-side is at a lower potential than the n-side, widening the depletion region and allowing only a small reverse leakage current before breakdown.

**79. What is the cut-in or knee voltage?**  
A practical description of the forward voltage region where diode current begins increasing appreciably; it is not a perfectly fixed universal threshold.

**80. What is reverse breakdown?**  
A condition in which reverse current rises sharply due to a breakdown mechanism. Current must be limited by an appropriate circuit in a properly rated, supervised setup.

**81. What is a Zener diode?**  
A diode designed to operate in its specified reverse-breakdown region for voltage regulation or reference applications.

**82. Why is a series resistor commonly used with a Zener diode?**  
It limits current and helps keep the diode within its permitted operating range.

**83. What is Zener voltage?**  
The specified reverse voltage associated with the Zener diode's breakdown/regulation region at a stated test current and temperature.

**84. What is the difference between Zener and avalanche breakdown?**  
Zener breakdown is associated primarily with strong electric fields and quantum tunnelling in heavily doped junctions; avalanche breakdown is associated with impact ionization. Practical devices may involve both mechanisms.

**85. What is the dynamic resistance of a Zener diode?**  
The small-signal ratio (r_z=\Delta V_z/\Delta I_z) around a specified operating point in breakdown.

**86. Why must the diode's power rating be considered?**  
The dissipated power must remain within the device's permitted rating; exceeding it can damage the component.

---

# Experiment 8 — Boolean Functions Using Logic Gates

**87. What is a logic gate?**  
A digital circuit that performs a Boolean operation on one or more binary inputs to produce a binary output.

**88. What are the basic logic gates?**  
AND, OR and NOT.

**89. What is the output of an AND gate?**  
It is 1 only when all inputs are 1.

**90. What is the output of an OR gate?**  
It is 1 when at least one input is 1.

**91. What does a NOT gate do?**  
It complements its input: 0 becomes 1 and 1 becomes 0.

**92. What is a NAND gate?**  
The complement of AND: (Y=\overline{AB}).

**93. What is a NOR gate?**  
The complement of OR: (Y=\overline{A+B}).

**94. Why are NAND and NOR called universal gates?**  
Any Boolean function can be implemented using only NAND gates or only NOR gates.

**95. What is an XOR gate?**  
For two inputs, it outputs 1 when the inputs differ: (Y=A\oplus B=\overline A B+A\overline B).

**96. What is an XNOR gate?**  
It outputs 1 when its two inputs are equal; it is the complement of XOR.

**97. What is a truth table?**  
A table listing the output for every possible combination of input values.

**98. State De Morgan’s theorems.**  
\(\overline{A+B}=\overline A\,\overline B\) and \(\overline{AB}=\overline A+\overline B\).

**99. What is the difference between combinational and sequential logic?**  
Combinational outputs depend only on present inputs; sequential outputs depend on present inputs and stored state/history.

**100. Why can real logic IC outputs differ from ideal Boolean assumptions?**  
Real devices have finite propagation delay, voltage thresholds, fan-out limits, loading and supply constraints.

---

# Experiment 9 — Operational-Amplifier Circuits

**101. What is an operational amplifier?**  
A high-gain differential amplifier that amplifies the voltage difference between its non-inverting and inverting inputs.

**102. What are the two input terminals called?**  
The non-inverting input (+) and inverting input (−).

**103. What is the ideal open-loop gain of an op-amp?**  
Infinite in the ideal model.

**104. What is virtual short in a negatively fed-back ideal op-amp?**  
When operating in its linear region with negative feedback, the input-terminal voltages are approximately equal, although the terminals are not physically shorted.

**105. What is virtual ground?**  
A node held approximately at ground potential by negative feedback even though it is not directly connected to ground.

**106. What is the gain of an ideal inverting amplifier?**  
(A_v=-R_f/R_{in}). The negative sign indicates phase inversion.

**107. What is the gain of an ideal non-inverting amplifier?**  
(A_v=1+R_f/R_1), for the standard feedback network.

**108. What is a voltage follower?**  
A non-inverting unity-gain buffer with output connected to the inverting input; its voltage gain is approximately 1.

**109. Why is negative feedback used?**  
It stabilizes and controls closed-loop gain, improves linearity and generally reduces sensitivity to variations in the op-amp's open-loop parameters.

**110. What is input offset voltage?**  
The small differential input voltage required in a real op-amp to make its output zero under specified conditions.

**111. What is slew rate?**  
The maximum rate of change of output voltage, usually expressed in V/µs.

**112. What is output saturation?**  
The output reaches a limit near a supply rail and cannot follow the ideal linear output demanded by the input. The exact swing depends on the op-amp.

**113. Why does an op-amp need a power supply?**  
The supply rails provide the energy needed for the amplifier to produce its output signal.

**114. What is the difference between open-loop and closed-loop operation?**  
Open-loop operation has no intentional feedback path; closed-loop operation uses feedback, commonly to set a predictable gain.

**115. Why is an ideal op-amp model only an approximation?**  
Real op-amps have finite gain, bandwidth, input resistance, output resistance, slew rate and output swing, along with offset and noise.

**116. What assumptions are used for the standard inverting and non-inverting gain equations?**  
The op-amp is operating linearly with negative feedback, and the ideal or suitable high-gain approximation applies; the output is not saturated and component loading is negligible.

---

# General Laboratory Viva — Measurement, Errors and Reporting

**117. What is least count?**  
The smallest increment that an instrument scale or display can resolve.

**118. What is zero error?**  
A non-zero indication when the measured quantity should be zero.

**119. What is systematic error?**  
An error that shifts measurements in a consistent direction due to a cause such as calibration offset or instrument loading.

**120. What is random error?**  
Unpredictable variation among repeated measurements.

**121. Why are repeated readings useful?**  
They help assess repeatability, identify outliers and estimate a representative value when the measurement method permits averaging.

**122. What is percentage error relative to a reference value?**  
\(\%\text{ error}=\left|\frac{x_{measured}-x_{reference}}{x_{reference}}\right|\times100\%\), when the reference value is non-zero.

**123. What is the difference between a circuit diagram and a connection diagram?**  
A circuit diagram shows electrical relationships using symbols; a connection diagram indicates physical terminal-to-terminal wiring for specific equipment.

**124. Why should component ratings be checked?**  
Voltage, current and power ratings define safe operating limits. Exceeding them can damage equipment and create hazards.

**125. Why should power be isolated before changing connections?**  
It prevents unintended current flow, accidental short circuits and electric-shock hazards. Follow the laboratory's lockout/isolation and instructor procedures.

**126. Why should actual readings never be fabricated?**  
A fabricated observation cannot validate the circuit or experiment and makes the reported result scientifically unreliable.

**127. What should a good practical result statement include?**  
The measured or calculated quantity, numerical value, unit, relevant condition and whether the result agrees with the expected relationship.

**128. What is the difference between nominal and measured component value?**  
Nominal value is the labelled/design value; measured value is the value obtained with an instrument and may differ within tolerance and measurement uncertainty.

---

# Rapid-Revision Formula Sheet

| Topic | Formula / relationship |
|---|---|
| Thevenin load current | \(I_L=V_{th}/(R_{th}+R_L)\) |
| Thevenin–Norton conversion | \(V_{th}=I_N R_{th}\), \(R_N=R_{th}\) |
| Superposition | Total response = algebraic sum of individual source responses |
| Single-phase active power | \(P=VI\cos\phi\) |
| Three-ammeter method | \(P=\frac{R}{2}(I^2-I_R^2-I_L^2)\) |
| Balanced 3-phase active power | \(P=\sqrt3 V_L I_L\cos\phi\) |
| Star | \(V_L=\sqrt3V_{ph},\ I_L=I_{ph}\) |
| Delta | \(V_L=V_{ph},\ I_L=\sqrt3I_{ph}\) |
| Frequency | \(f=1/T\) |
| Sine-wave RMS | \(V_{rms}=V_p/\sqrt2\) (zero-offset sine) |
| Inverting op-amp | \(A_v=-R_f/R_{in}\) |
| Non-inverting op-amp | \(A_v=1+R_f/R_1\) |
| Zener power | \(P_z=V_z I_z\) |
| Zener dynamic resistance | \(r_z=\Delta V_z/\Delta I_z\) |

## Common viva mistakes to avoid

1. Saying superposition applies directly to power.
2. Deactivating dependent sources in a superposition or equivalent-resistance calculation.
3. Confusing open-circuit Thevenin voltage with short-circuit Norton current.
4. Mixing line and phase values in three-phase calculations.
5. Using a balanced-load formula without checking load balance.
6. Confusing a clipper (limits amplitude) with a clamper (shifts DC level).
7. Treating diode knee voltage as an exact universal constant.
8. Forgetting that Zener current and power must remain within device ratings.
9. Confusing XOR (inputs differ) with XNOR (inputs equal).
10. Applying op-amp gain equations when the output is saturated or negative feedback is absent.

## 20-question self-test

Try answering without looking above.

1. State Thevenin’s theorem.
2. How are (V_{th}) and (I_N) related?
3. Why are dependent sources retained?
4. Why is power not directly superimposed?
5. What does the three-ammeter method determine?
6. Define power factor.
7. State the balanced star line-phase relations.
8. State the balanced delta line-phase relations.
9. What is the role of an oscilloscope?
10. Distinguish accuracy and precision.
11. Distinguish clipping and clamping.
12. Why is a large RC time constant useful in a clamper?
13. What is the depletion region?
14. What is the purpose of a Zener diode?
15. Why is a series current-limiting resistor used in a Zener circuit?
16. Why are NAND and NOR universal?
17. State the XOR output condition.
18. What is virtual short?
19. State the inverting op-amp gain.
20. Give two reasons why practical readings differ from theory.

## Self-test answer key

1. Linear two-terminal network represented by (V_{th}) in series with (R_{th}).
2. (V_{th}=I_N R_{th}).
3. They are controlled by circuit variables and remain part of the network model.
4. Power is nonlinear in voltage/current.
5. Real power or power factor using the phasor relation and a known non-inductive resistor.
6. Ratio of real power to apparent power; for sinusoidal conditions, (cos\phi).
7. (V_L=\sqrt3V_{ph}), (I_L=I_{ph}).
8. (V_L=V_{ph}), (I_L=\sqrt3I_{ph}).
9. Displays voltage versus time.
10. Accuracy is closeness to accepted value; precision is repeatability.
11. A clipper limits part of a waveform; a clamper shifts its DC level.
12. It helps capacitor voltage remain nearly constant over a cycle.
13. Region near a PN junction depleted of mobile carriers.
14. Operates in reverse breakdown as a voltage reference/regulator within ratings.
15. To limit current and keep the device within its operating limits.
16. Either gate type alone can implement any Boolean function.
17. Output is 1 when inputs differ.
18. With negative feedback in linear operation, the input voltages are approximately equal.
19. (A_v=-R_f/R_{in}).
20. Component tolerances, meter loading, source variation, contact resistance, reading uncertainty.

---

*Prepared as a syllabus-aligned study aid for EE12002. Check the current laboratory manual, actual trainer, device datasheets and instructor directions for experiment-specific details.*
