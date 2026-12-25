# Lesson 93 — Integrated Practice Set 3 — Electrical Machines

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. Transformer ratio

**Question:** A transformer has N1=800 turns, N2=200 turns and V1=240 V. Find ideal secondary voltage.

**Solution:** V2/V1=N2/N1=200/800=0.25. V2=60 V.

### 2. Transformer current

**Question:** An ideal transformer supplies 600 W at 60 V secondary. Primary voltage is 240 V. Find secondary and primary currents.

**Solution:** I2=P/V2=600/60=10 A. Ideal input power=600 W, so I1=600/240=2.5 A.

### 3. EMF equation

**Question:** A transformer has 500 turns, frequency 50 Hz and maximum core flux 0.002 Wb. Find induced RMS emf.

**Solution:** E=4.44fNΦm=4.44×50×500×0.002=222 V.

### 4. Transformer efficiency

**Question:** A transformer takes 1,000 W input and supplies 920 W output. Find efficiency and total losses.

**Solution:** η=920/1000×100=92%. Losses=1000−920=80 W.

### 5. Synchronous speed

**Question:** Find synchronous speed of a 6-pole, 50 Hz induction motor.

**Solution:** Ns=120×50/6=1000 rpm.

### 6. Slip and rotor frequency

**Question:** A 4-pole, 50 Hz motor runs at 1,440 rpm. Find slip and rotor frequency.

**Solution:** Ns=120×50/4=1500 rpm. s=(1500−1440)/1500=0.04=4%. fr=sf=2 Hz.

### 7. DC generated emf

**Question:** A DC generator has P=4, Φ=0.02 Wb, Z=400, N=1,000 rpm and A=4 parallel paths. Find generated emf.

**Solution:** Eg=PΦZN/(60A)=4×0.02×400×1000/(60×4)=133.33 V.

### 8. DC motor back emf

**Question:** A DC motor is supplied at 220 V. Armature current is 20 A and armature resistance is 0.5 Ω. Ignore brush drop; find back emf.

**Solution:** Eb=V−IaRa=220−20×0.5=210 V.

### 9. Starting current concept

**Question:** Why is the starting current of a DC motor potentially high?

**Solution:** At standstill, back emf is zero. With small armature resistance, the initial current approximates V/Ra and can be excessive without current limiting.

### 10. Motor speed concept

**Question:** Why does an induction motor not reach synchronous speed under load?

**Solution:** At synchronous speed, relative speed between the rotating field and rotor is zero, so rotor emf/current and electromagnetic torque vanish in the ideal model. A nonzero slip is needed to produce torque.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
