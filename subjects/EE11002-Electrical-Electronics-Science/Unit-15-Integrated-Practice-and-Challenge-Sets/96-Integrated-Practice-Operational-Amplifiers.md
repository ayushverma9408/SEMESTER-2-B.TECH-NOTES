# Lesson 96 — Integrated Practice Set 6 — Operational Amplifiers

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. Inverting gain

**Question:** An inverting amplifier has Rin=5 kΩ and Rf=25 kΩ. Find gain.

**Solution:** Av=−Rf/Rin=−25/5=−5.

### 2. Output voltage

**Question:** For the preceding amplifier, input is +0.4 V. Find ideal output.

**Solution:** Vo=−5×0.4=−2 V, provided the op-amp remains in its linear output range.

### 3. Non-inverting gain

**Question:** A non-inverting amplifier has Rf=40 kΩ and Rg=10 kΩ. Find gain.

**Solution:** Av=1+Rf/Rg=1+4=5.

### 4. Summing amplifier

**Question:** An inverting summer has Rf=10 kΩ, V1=1 V through R1=10 kΩ and V2=2 V through R2=20 kΩ. Find output.

**Solution:** Vo=−Rf(V1/R1+V2/R2)=−10k(1/10k+2/20k)=−2 V.

### 5. Difference amplifier

**Question:** A matched difference amplifier has R2/R1=4, V2=0.8 V and V1=0.3 V. Find output for Vo=(R2/R1)(V2−V1).

**Solution:** Vo=4(0.8−0.3)=2 V.

### 6. Integrator

**Question:** An ideal inverting integrator has R=100 kΩ and C=0.1 μF. A constant +1 V input is applied for 10 ms from zero initial output. Find output change.

**Solution:** RC=100,000×0.1×10⁻⁶=0.01 s. ΔVo=−(1/RC)ViΔt=−(1/0.01)×1×0.01=−1 V.

### 7. Differentiator

**Question:** An ideal inverting differentiator has Rf=100 kΩ and C=0.01 μF. Input is a ramp rising at 2 V/ms. Find output.

**Solution:** RfC=100,000×0.01×10⁻⁶=0.001 s. dVi/dt=2,000 V/s. Vo=−RfC(dVi/dt)=−0.001×2000=−2 V.

### 8. Virtual short

**Question:** When can V+≈V− be assumed?

**Solution:** When negative feedback is present and the op-amp is operating in its linear region with sufficient output swing. It is not a general rule for open-loop or saturated operation.

### 9. Slew rate

**Question:** An op-amp slew rate is 0.5 V/μs. What minimum time is needed for output to change by 5 V at the maximum rate?

**Solution:** t=ΔV/SR=5/0.5=10 μs.

### 10. Output swing

**Question:** An ideal calculation gives 14 V output, but the op-amp is powered from ±12 V rails. What should be concluded?

**Solution:** The ideal result is not attainable; the real output is limited by its supply-dependent output swing and will saturate or clip.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
