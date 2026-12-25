# Lesson 95 — Integrated Practice Set 5 — BJT and MOSFET

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. BJT currents

**Question:** A transistor has base current 40 μA and β=100 in active mode. Find collector and emitter currents.

**Solution:** IC=βIB=100×40 μA=4 mA. IE=IC+IB=4.04 mA.

### 2. BJT alpha-beta

**Question:** A transistor has α=0.98. Find β.

**Solution:** β=α/(1−α)=0.98/0.02=49.

### 3. Fixed-bias analysis

**Question:** An NPN transistor has VCC=10 V, RB=470 kΩ, RC=1 kΩ, VBE=0.7 V, β=100 and grounded emitter. Estimate IB, IC and VCE, then check active operation.

**Solution:** IB=(10−0.7)/470k=19.79 μA. IC≈1.979 mA. VCE=10−1.979=8.021 V. This is far above a typical saturation voltage, consistent with active operation in this simplified model.

### 4. BJT saturation check

**Question:** A circuit calculation predicts IC=8 mA, but the collector supply and resistor can provide at most 3 mA. What does this imply?

**Solution:** The active-region prediction is not physically supportable by the collector circuit. The transistor will enter saturation or be limited by the external circuit; do not retain IC=βIB.

### 5. NMOS region

**Question:** An enhancement NMOS has Vth=1.5 V, VGS=4 V and VDS=1 V. Identify region.

**Solution:** Overdrive=4−1.5=2.5 V. Since 0≤1<2.5 V, it is in triode/linear region in the basic long-channel model.

### 6. NMOS saturation

**Question:** For the same device, VDS=3 V. Identify region.

**Solution:** VDS=3 V≥VGS−Vth=2.5 V, so it is in saturation in the basic long-channel model.

### 7. MOSFET gate

**Question:** Why is steady-state gate current ideally zero?

**Solution:** The gate is insulated from the channel by an oxide layer, so there is no direct conductive gate-channel path in the ideal model. Real devices have leakage and require transient charging current.

### 8. BJT operation

**Question:** Which BJT region is used for linear amplification?

**Solution:** The forward-active region, with base-emitter forward biased and base-collector reverse biased for a typical NPN transistor.

### 9. Thermal stability

**Question:** Why can temperature changes affect BJT bias?

**Solution:** Junction leakage and current gain can vary with temperature, and base-emitter voltage generally decreases as temperature rises. Poor bias stability can shift the operating point.

### 10. Device comparison

**Question:** State one advantage and one limitation of a MOSFET compared with a BJT.

**Solution:** A MOSFET has very high input resistance and low steady-state gate drive in the ideal model; its gate oxide is sensitive to electrostatic damage and its capacitances affect switching.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
