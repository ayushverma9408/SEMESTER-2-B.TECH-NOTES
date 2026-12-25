# Lesson 94 — Integrated Practice Set 4 — Diodes and Rectifiers

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. Diode model

**Question:** A silicon diode is modelled with a 0.7 V forward drop and is in series with 1 kΩ across a 5 V source. Find current.

**Solution:** I=(5−0.7)/1000=4.3 mA, assuming forward conduction and the constant-drop model.

### 2. Half-wave average

**Question:** An ideal half-wave rectifier has input peak 30 V and resistive load 300 Ω. Find average output voltage and average load current.

**Solution:** VDC=Vm/π=30/π=9.55 V. IDC=9.55/300=31.8 mA.

### 3. Full-wave average

**Question:** An ideal full-wave rectifier has peak output 20 V across a resistive load. Find average output voltage.

**Solution:** VDC=2Vm/π=40/π=12.73 V.

### 4. Bridge PIV

**Question:** A bridge rectifier is supplied by a secondary with 18 V RMS across its full winding. Find ideal peak inverse voltage per diode.

**Solution:** Vm=√2×18=25.46 V. For a bridge, PIV per diode is approximately Vm=25.46 V.

### 5. Centre-tapped PIV

**Question:** A centre-tapped full-wave rectifier has 12 V RMS across each half-secondary. Find ideal PIV per diode.

**Solution:** Peak of each half-secondary=√2×12=16.97 V. Centre-tapped PIV per diode=2Vm=33.94 V.

### 6. Zener current

**Question:** A 12 V Zener is supplied from 20 V through 400 Ω and feeds a 1.2 kΩ load. Find series, load and Zener currents.

**Solution:** IS=(20−12)/400=20 mA. IL=12/1200=10 mA. IZ=20−10=10 mA.

### 7. Zener power

**Question:** For the preceding regulator, find Zener power.

**Solution:** PZ=VZIZ=12×0.01=0.12 W. Confirm the actual diode rating and operating-current limits.

### 8. Ripple frequency

**Question:** A full-wave rectifier is connected to 60 Hz AC. Find ripple frequency.

**Solution:** fripple=2f=120 Hz.

### 9. Clipper concept

**Question:** What is the function of a biased clipper?

**Solution:** It limits a waveform when it crosses a selected reference level determined by the bias source and diode arrangement.

### 10. Clamper concept

**Question:** What does a clamper change ideally?

**Solution:** It shifts the DC level of a waveform while ideally retaining its peak-to-peak amplitude.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
