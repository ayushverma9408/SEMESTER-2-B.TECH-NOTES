# EE11002 — Unit IV Question Bank: Electrical Machines

**Course:** Electrical and Electronics Science  
**Unit:** IV — Electrical Machines  
**Question provenance:** Original syllabus-aligned practice; not verified PYQs.

This bank follows the Unit IV scope and the four linked Unit IV lessons in the subject notes. It covers DC-machine fundamentals, transformer construction and operation, transformer EMF/losses/efficiency, and three-phase induction motors. Use instructor-provided coverage if it differs from this revision bank.

## 1. Syllabus checklist

- [ ] Explain the construction and energy-conversion principle of a DC machine.
- [ ] Distinguish DC generator and DC motor operation.
- [ ] Explain commutator, brushes, field winding and armature.
- [ ] Apply the DC machine EMF equation and back-emf relation.
- [ ] State the DC motor torque relation and field-excitation types.
- [ ] Explain transformer construction, mutual induction and applications.
- [ ] Distinguish step-up, step-down and isolation transformers.
- [ ] Apply the turns/voltage ratio and ideal current ratio.
- [ ] Derive/use the transformer EMF equation.
- [ ] Explain copper, hysteresis and eddy-current losses.
- [ ] Calculate transformer efficiency and voltage regulation.
- [ ] Explain the construction and rotating-field principle of a three-phase induction motor.
- [ ] Calculate synchronous speed, slip and rotor frequency.
- [ ] Distinguish squirrel-cage and wound-rotor motors.

## 2. Formula sheet

### DC machines

Generated or back emf (simple DC machine model):

$$E=\frac{P\Phi ZN}{60A}$$

- $P$: number of poles; $\Phi$: flux per pole in Wb.
- $Z$: total armature conductors; $N$: speed in rpm.
- $A$: number of parallel paths.
- Simplex lap winding: $A=P$; simplex wave winding: $A=2$.

Motor back emf:

$$E_b=V-I_aR_a$$

Electromagnetic torque relation:

$$T=k\Phi I_a$$

### Transformers

Ideal voltage/turns ratio:

$$\frac{V_1}{V_2}=\frac{N_1}{N_2}$$

Ideal current ratio and power balance:

$$\frac{I_1}{I_2}=\frac{N_2}{N_1},\qquad V_1I_1=V_2I_2$$

Sinusoidal-flux EMF equation:

$$E_1=4.44fN_1\Phi_m,\qquad E_2=4.44fN_2\Phi_m$$

Copper loss:

$$P_{cu}=I_1^2R_1+I_2^2R_2$$

Efficiency:

$$\eta=\frac{P_{out}}{P_{in}}\times100
=\frac{P_{out}}{P_{out}+P_{loss}}\times100$$

For a single-phase load:

$$P_{out}=V_2I_2\cos\phi$$

Voltage regulation (using full-load voltage as denominator):

$$\%VR=\frac{V_{NL}-V_{FL}}{V_{FL}}\times100$$

Maximum efficiency condition:

$$P_{cu}=P_i$$

### Three-phase induction motor

Synchronous speed:

$$N_s=\frac{120f}{P}$$

Slip:

$$s=\frac{N_s-N_r}{N_s},\qquad \%s=100s$$

Rotor frequency:

$$f_r=sf$$

## 3. Worked examples

### Example 1 — DC generator EMF

A 4-pole DC generator has 400 armature conductors, flux per pole 0.02 Wb, speed 1200 rpm and 4 parallel paths. Find generated emf.

**Solution**

$$E=\frac{P\Phi ZN}{60A}
=\frac{4(0.02)(400)(1200)}{60(4)}
=\boxed{160\text{ V}}$$

### Example 2 — DC generator with wave winding

A 6-pole wave-wound generator has 600 conductors, flux per pole 0.015 Wb and speed 1000 rpm. Find generated emf.

For simplex wave winding, $A=2$.

$$E=\frac{6(0.015)(600)(1000)}{60(2)}
=\boxed{450\text{ V}}$$

### Example 3 — DC motor back emf

A DC motor is supplied at 220 V. Armature current is 20 A and armature resistance is 0.5 ohm. Find back emf.

$$E_b=V-I_aR_a=220-(20)(0.5)=\boxed{210\text{ V}}$$

### Example 4 — Transformer turns ratio

A transformer has 1000 primary turns and 200 secondary turns. If primary voltage is 230 V, find ideal secondary voltage.

$$V_2=V_1\frac{N_2}{N_1}
=230\frac{200}{1000}=\boxed{46\text{ V}}$$

### Example 5 — Ideal transformer current

An ideal transformer reduces 400 V to 100 V. The secondary supplies 8 A. Find primary current.

$$V_1I_1=V_2I_2$$

$$I_1=\frac{100(8)}{400}=\boxed{2\text{ A}}$$

### Example 6 — Transformer EMF

A winding has 500 turns, frequency 50 Hz and maximum core flux 0.01 Wb. Find RMS induced emf.

$$E=4.44fN\Phi_m=4.44(50)(500)(0.01)
=\boxed{1110\text{ V}}$$

### Example 7 — Transformer efficiency

A transformer delivers 8 kW and has total losses of 320 W. Find efficiency.

$$\eta=\frac{8000}{8000+320}\times100
=\boxed{96.15\%}$$

### Example 8 — Voltage regulation

No-load secondary voltage is 250 V and full-load terminal voltage is 240 V. Find regulation using full-load voltage as denominator.

$$\%VR=\frac{250-240}{240}\times100
=\boxed{4.17\%}$$

### Example 9 — Induction-motor speed and slip

A 4-pole, 50 Hz induction motor runs at 1440 rpm. Find synchronous speed and percentage slip.

$$N_s=\frac{120(50)}{4}=1500\text{ rpm}$$

$$s=\frac{1500-1440}{1500}=0.04$$

Therefore, slip is **4%**.

### Example 10 — Rotor frequency

A 6-pole, 50 Hz induction motor runs at 970 rpm. Find synchronous speed, slip and rotor frequency.

$$N_s=\frac{120(50)}{6}=1000\text{ rpm}$$

$$s=\frac{1000-970}{1000}=0.03$$

$$f_r=sf=0.03(50)=\boxed{1.5\text{ Hz}}$$

## 4. Practice questions

### A. One- and two-mark questions

1. Define a DC machine.
2. State the energy conversion in a DC generator and in a DC motor.
3. What is the function of the commutator?
4. Which Fleming rule is used for a DC motor? Which is used for a generator?
5. Define back emf.
6. Write the EMF equation of a DC machine and define its symbols.
7. Distinguish lap and wave winding in terms of parallel paths for simplex winding.
8. State the torque relation of a DC machine.
9. Define a transformer and name its operating principle.
10. Why does a transformer require alternating flux?
11. Define step-up and step-down transformers.
12. Why is a transformer core laminated?
13. Write the transformer EMF equation.
14. Name the two main categories of transformer losses.
15. State the condition for maximum transformer efficiency.
16. Define synchronous speed and slip.
17. Why does an induction motor require slip to produce torque?
18. Write the expression for rotor frequency.
19. Name the two common three-phase induction-motor rotor types.
20. State one application of a three-phase induction motor.

### B. Numerical and short-answer questions

21. A 4-pole lap-wound generator has 480 conductors, flux per pole 0.025 Wb and speed 900 rpm. Find generated emf.
22. A DC motor takes 15 A from a 200 V supply. Armature resistance is 0.4 ohm. Find back emf.
23. A DC machine has flux 0.03 Wb and armature current 25 A. If $T=k\Phi I_a$ with $k=20$, find electromagnetic torque.
24. A transformer has 1200 primary turns and 300 secondary turns. Primary voltage is 240 V. Find ideal secondary voltage and state its type.
25. An ideal transformer has a 5:1 primary-to-secondary turns ratio. If secondary current is 10 A, find primary current.
26. A transformer has 200 turns, 50 Hz frequency and maximum flux 0.02 Wb. Find RMS induced emf in that winding.
27. A transformer delivers 12 kW with total losses of 600 W. Find efficiency.
28. A transformer has 230 V no-load and 220 V full-load secondary voltage. Find percentage regulation using full-load voltage as denominator.
29. A 4-pole, 50 Hz induction motor runs at 1470 rpm. Find synchronous speed and slip percentage.
30. A 6-pole, 60 Hz induction motor runs at 1140 rpm. Find synchronous speed, slip and rotor frequency.
31. Explain why a three-phase induction motor rotor cannot sustain normal motoring torque at synchronous speed.
32. Compare squirrel-cage and wound-rotor induction motors.
33. Explain the difference between copper loss and core loss in a transformer.
34. A transformer has constant iron loss of 180 W. At a particular load its copper loss is 180 W. Explain what can be concluded about efficiency at that load.
35. Explain why the secondary voltage of a practical transformer can change when load is connected.
36. Explain the role of the stator and rotor in a three-phase induction motor.

## 5. Answer key

1. A rotating electrical machine that converts electrical energy to mechanical energy or vice versa.
2. Generator: mechanical to electrical; motor: electrical to mechanical.
3. In generator operation it mechanically rectifies the internally induced alternating emf to give unidirectional terminal output; in motor operation it helps maintain unidirectional torque.
4. Motor: left-hand rule; generator: right-hand rule.
5. The induced armature emf in a running motor that opposes the applied voltage.
6. $E=P\Phi ZN/(60A)$; symbols are defined in the formula sheet.
7. Simplex lap: $A=P$; simplex wave: $A=2$.
8. $T=k\Phi I_a$.
9. A static AC device transferring energy by mutual induction.
10. Changing flux is required to induce emf in the windings.
11. Step-up raises secondary voltage; step-down lowers it.
12. To reduce eddy-current loss.
13. $E=4.44fN\Phi_m$ for sinusoidal flux.
14. Copper loss and core (iron) loss.
15. Variable copper loss equals constant iron loss.
16. Synchronous speed is the speed of the rotating stator field; slip is the fractional speed difference between field and rotor.
17. Relative motion induces rotor emf and current; their interaction with the field produces torque.
18. $f_r=sf$.
19. Squirrel-cage and wound/slip-ring.
20. Pumps, fans, conveyors, compressors or industrial drives.
21. Lap winding: $A=P=4$. $E=4(0.025)(480)(900)/(60(4))=\boxed{180\text{ V}}$.
22. $E_b=200-15(0.4)=\boxed{194\text{ V}}$.
23. $T=20(0.03)(25)=\boxed{15\text{ N m}}$.
24. $V_2=240(300/1200)=\boxed{60\text{ V}}$; step-down.
25. $I_1/I_2=N_2/N_1=1/5$, so $I_1=\boxed{2\text{ A}}$.
26. $E=4.44(50)(200)(0.02)=\boxed{888\text{ V}}$.
27. $\eta=12000/(12000+600)\times100=\boxed{95.24\%}$.
28. $(230-220)/220\times100=\boxed{4.55\%}$.
29. $N_s=1500$ rpm; $s=(1500-1470)/1500=0.02=\boxed{2\%}$.
30. $N_s=120(60)/6=1200$ rpm; $s=(1200-1140)/1200=0.05$; $f_r=0.05(60)=\boxed{3\text{ Hz}}$.
31. At synchronous speed there is no relative motion between rotor and rotating field, so induced rotor emf/current and electromagnetic torque become zero in the ideal model.
32. Squirrel-cage uses bars shorted by end rings and is robust/simple; wound rotor has a three-phase rotor winding connected to slip rings and can permit external rotor resistance.
33. Copper loss is winding $I^2R$ heating and varies with load current squared; core loss consists mainly of hysteresis and eddy-current losses and is approximately constant at fixed voltage and frequency.
34. Copper loss equals iron loss, which is the condition for maximum efficiency under the usual transformer model.
35. Winding resistance and leakage reactance cause internal voltage drops that depend on load current and power factor.
36. The stator carries three-phase windings that create the rotating field; the rotor develops induced current and electromagnetic torque.

## 6. Fifty-mark mock examination

**Suggested time:** 90 minutes  
**Total:** 50 marks  
**Status:** Original mock paper, not a past paper.

### Section A — Very short answers (10 × 1 = 10)

1. State the energy conversion in a DC generator.
2. Name the rule used to find motor force direction.
3. Write the DC machine EMF equation.
4. Define back emf.
5. State the principle of a transformer.
6. Write the ideal transformer voltage ratio.
7. Name one transformer core loss.
8. Write the expression for synchronous speed.
9. Define slip.
10. Write the rotor-frequency relation.

### Section B — Short answers (5 × 4 = 20)

11. Explain the function of the yoke, field winding, armature, commutator and brushes in a DC machine.
12. A 4-pole wave-wound generator has 500 conductors, flux per pole 0.02 Wb and speed 1000 rpm. Calculate generated emf.
13. Explain transformer mutual induction and distinguish step-up from step-down operation.
14. A transformer delivers 6 kW and has 300 W total losses. Calculate efficiency. Also state the condition for maximum efficiency.
15. Explain the rotating magnetic field in a three-phase induction motor and define slip.

### Section C — Long/numerical answers (2 × 10 = 20)

16. (a) Derive the transformer EMF equation for sinusoidal flux. (4)  
    (b) A transformer has 800 primary turns and 200 secondary turns. It is supplied at 240 V, 50 Hz. Find ideal secondary voltage. (2)  
    (c) If maximum core flux is 0.01 Wb, calculate the secondary induced emf using the EMF equation. (2)  
    (d) Explain copper and core losses. (2)

17. (a) Explain the construction and working principle of a three-phase induction motor. (4)  
    (b) A 4-pole, 50 Hz motor runs at 1455 rpm. Calculate synchronous speed and percentage slip. (3)  
    (c) Calculate rotor frequency. (1)  
    (d) Distinguish squirrel-cage and wound-rotor motors. (2)

### Mock-paper answer outline

- **Q1–10:** Mechanical to electrical; left-hand rule; $P\Phi ZN/(60A)$; opposing induced motor emf; mutual induction; $V_1/V_2=N_1/N_2$; hysteresis or eddy-current; $120f/P$; $(N_s-N_r)/N_s$; $sf$.
- **Q11:** Describe the five named components and their functions.
- **Q12:** Wave winding has $A=2$: $E=4(0.02)(500)(1000)/(60(2))=\boxed{333.33\text{ V}}$.
- **Q13:** AC primary flux links secondary and induces emf; step-up has $N_2>N_1$, step-down has $N_2<N_1$.
- **Q14:** $\eta=6000/6300\times100=\boxed{95.24\%}$; maximum efficiency when copper loss equals iron loss.
- **Q15:** Balanced three-phase currents create a rotating field; define slip and explain the need for relative motion.
- **Q16(a):** With $\Phi=\Phi_m\sin(2\pi ft)$, average emf per half-cycle is $4fN\Phi_m$; RMS/sinusoidal form is $1.11$ times average, giving $4.44fN\Phi_m$. (b) $V_2=60$ V. (c) $E_2=4.44(50)(200)(0.01)=444$ V. (d) Winding $I^2R$ loss versus hysteresis/eddy-current core loss.
- **Q17(a):** Stator, rotor, three-phase rotating field, induced rotor current and torque. (b) $N_s=1500$ rpm; $s=(1500-1455)/1500=0.03=3\%$. (c) $f_r=0.03(50)=1.5$ Hz. (d) Bars/end rings versus wound rotor and slip rings.

## 7. Common mistakes to avoid

1. Confusing the motor back emf with the applied terminal voltage.
2. Omitting the parallel-path count $A$ in the DC EMF equation.
3. Using $A=2$ for a simplex lap winding; it is $A=P$.
4. Reversing the transformer current ratio: current ratio is inverse of turns ratio.
5. Using maximum flux in the transformer EMF equation without converting units to Wb.
6. Confusing peak emf with RMS emf; the $4.44$ equation gives RMS.
7. Treating transformer copper loss as constant at every load.
8. Reporting slip as a percentage without multiplying the fractional value by 100.
9. Using rotor speed in the synchronous-speed formula.
10. Forgetting that rotor frequency is slip multiplied by supply frequency.

## 8. Readiness tracker

- [ ] I can sketch and label a basic DC machine and explain each major part.
- [ ] I can distinguish generator and motor action and apply the relevant rules.
- [ ] I can solve DC EMF and back-emf numericals with units.
- [ ] I can explain transformer mutual induction and winding ratios.
- [ ] I can solve transformer EMF, efficiency and regulation numericals.
- [ ] I can classify transformer losses and explain their dependence on load.
- [ ] I can explain the rotating field and induction-motor torque production.
- [ ] I can solve synchronous-speed, slip and rotor-frequency problems.
- [ ] I can complete the mock paper within the suggested time.
- [ ] I have corrected every mistake in my error log.

## Safety and practical boundary

This is a theory and examination resource. Do not use these notes as instructions to wire, energise, open, repair or test mains equipment, transformers or rotating machines. Practical demonstrations and measurements must use approved equipment under qualified instructor supervision.
