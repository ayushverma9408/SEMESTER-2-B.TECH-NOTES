# Lesson 17 — Transformer EMF Equation, Losses and Efficiency

## 1. EMF equation

Assume sinusoidal core flux:

$$\Phi=\Phi_m\sin\omega t$$

By Faraday's law, induced emf is related to the rate of change of flux linkage. For sinusoidal flux, the RMS induced emf is:

$$\boxed{E=4.44fN\Phi_m}$$

Thus:

$$E_1=4.44fN_1\Phi_m,\qquad E_2=4.44fN_2\Phi_m$$

where $f$ is frequency (Hz), $N$ is turns and $\Phi_m$ is maximum flux per pole (Wb). The constant 4.44 follows from the RMS value of a sinusoidal induced emf.

### Example 1

A transformer has 500 primary turns, 100 secondary turns, 50 Hz frequency and maximum flux 0.01 Wb.

$$E_1=4.44(50)(500)(0.01)=1110\text{ V}$$

$$E_2=4.44(50)(100)(0.01)=222\text{ V}$$

## 2. Ideal and practical transformer

An ideal transformer has no winding resistance, leakage flux or core loss, and efficiency is 100%.

A practical transformer has winding resistance, leakage flux and core losses. Therefore output power is less than input power.

## 3. Transformer losses

### Copper loss

Winding resistance causes heating:

$$P_{cu}=I_1^2R_1+I_2^2R_2$$

Copper loss varies approximately as load current squared.

### Core loss

- **Hysteresis loss:** energy dissipated during repeated magnetization cycles.
- **Eddy-current loss:** circulating currents induced in the core.

At fixed voltage and frequency, core loss is approximately constant with load. Laminations reduce eddy-current loss; suitable core material reduces hysteresis loss.

Other small losses can include stray-load and dielectric losses.

## 4. Efficiency

$$\boxed{\eta=\frac{P_{out}}{P_{in}}\times100\%}$$

Since input power equals output plus losses:

$$\eta=\frac{P_{out}}{P_{out}+P_{loss}}\times100\%$$

For a single-phase load:

$$P_{out}=V_2I_2\cos\phi$$

### Example 2

Output is 5 kW and total losses are 250 W.

$$\eta=\frac{5000}{5000+250}\times100\%=95.24\%$$

## 5. Voltage regulation

Voltage regulation indicates secondary voltage change from no-load to a specified load, with primary voltage held constant.

A common definition is:

$$\boxed{\%\text{VR}=\frac{V_{NL}-V_{FL}}{V_{FL}}\times100}$$

where $V_{NL}$ is no-load voltage and $V_{FL}$ is full-load terminal voltage. Check the denominator convention stated in a particular question.

### Example 3

No-load voltage is 240 V and full-load voltage is 230 V.

$$\%\text{VR}=\frac{240-230}{230}\times100=4.35\%$$

## 6. Condition for maximum efficiency

For a transformer, maximum efficiency occurs when variable copper loss equals constant iron/core loss:

$$\boxed{P_{cu}=P_i}$$

## 7. Practice and answers

1. Write the EMF equation. **Answer:** $E=4.44fN\Phi_m$.
2. $N=1000$, $f=50$ Hz, $\Phi_m=0.005$ Wb. Find emf. **Answer:** 1110 V.
3. Distinguish copper and core losses. **Answer:** Winding $I^2R$ loss versus hysteresis and eddy-current losses.
4. Output is 10 kW and losses are 400 W. Find efficiency. **Answer:** $10000/10400\times100=96.15\%$.
5. $V_{NL}=250$ V and $V_{FL}=240$ V. Find regulation. **Answer:** $(250-240)/240\times100=4.17\%$.
6. State maximum-efficiency condition. **Answer:** Copper loss equals iron loss.

**Quick revision:** $E=4.44fN\Phi_m$; efficiency = output/input; maximum efficiency when copper loss = core loss.