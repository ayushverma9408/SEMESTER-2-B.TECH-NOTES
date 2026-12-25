# Lesson 97 — Integrated Practice Set 7 — Digital Electronics

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. Boolean simplification

**Question:** Simplify F=A+AB.

**Solution:** By absorption, A+AB=A.

### 2. De Morgan

**Question:** Apply De Morgan's theorem to (AB+C)'.

**Solution:** (AB+C)'=(AB)'C'= (A'+B')C'.

### 3. XOR identity

**Question:** Write A XOR B in SOP form.

**Solution:** A⊕B=A'B+AB'.

### 4. K-map grouping

**Question:** For F(A,B,C)=Σm(0,2,4,6), simplify.

**Solution:** Minterms 000,010,100,110 all have C=0 while A and B vary. Therefore F=C'.

### 5. Don't-care use

**Question:** What is the correct treatment of a don't-care cell in K-map minimisation?

**Solution:** It may be treated as 0 or 1 if doing so helps create a larger valid group; it may also be left unused.

### 6. Half adder

**Question:** For A=1 and B=1, find sum and carry.

**Solution:** S=A⊕B=0; C=AB=1.

### 7. Full adder

**Question:** For A=1, B=0 and Cin=1, find sum and carry-out.

**Solution:** S=1⊕0⊕1=0. Cout=AB+ACin+BCin=0+1+0=1.

### 8. MUX size

**Question:** How many select lines are needed for a 32:1 MUX?

**Solution:** Five, because 2⁵=32.

### 9. MUX implementation

**Question:** Implement F(A,B,C)=Σm(1,3,4,6) using a 4:1 MUX with A,B as select lines. Find data inputs as functions of C.

**Solution:** AB=00: outputs for C=0,1 are 0,1, so I0=C. AB=01: outputs 0,1, so I1=C. AB=10: outputs 1,0, so I2=C'. AB=11: outputs 1,0, so I3=C'. Thus I0=C, I1=C, I2=C', I3=C'.

### 10. DEMUX

**Question:** How many select lines are needed for a 1:16 DEMUX?

**Solution:** Four, because 2⁴=16.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
