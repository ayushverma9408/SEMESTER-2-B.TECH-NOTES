# Lesson 21 — Half-Wave Rectifier

## 1. What is rectification?

Rectification converts an alternating input into a unidirectional output. A half-wave rectifier uses one diode and passes only one half-cycle of the input waveform to the load.

## 2. Circuit and operation

A basic circuit consists of an AC source, one diode and a load resistor $R_L$ in series.

- **Positive half-cycle** (for the chosen diode orientation): diode is forward biased; current flows through the load.
- **Negative half-cycle:** diode is reverse biased; load current is approximately zero.

The output is pulsating DC, not smooth constant DC.

## 3. Ideal output waveform

For an ideal diode and sinusoidal input:

$$v_s=V_m\sin\omega t$$

$$v_o=\begin{cases}
V_m\sin\omega t,&0<\omega t<\pi\\
0,&\pi<\omega t<2\pi
\end{cases}$$

The waveform repeats every cycle. Reversing the diode orientation passes the opposite half-cycle and reverses output polarity.

## 4. Average (DC) output voltage

For an ideal half-wave rectified sine wave:

$$\boxed{V_{DC}=\frac{V_m}{\pi}}$$

Similarly, for a resistive load:

$$I_{DC}=\frac{I_m}{\pi}$$

where $V_m$ and $I_m$ are peak output voltage and current.

## 5. RMS output

$$\boxed{V_{rms}=\frac{V_m}{2}}$$

$$I_{rms}=\frac{I_m}{2}$$

RMS is based on the square of the waveform; do not confuse it with the average value.

## 6. Ripple frequency

For supply frequency $f$, the half-wave output pulse repeats once per input cycle:

$$f_r=f$$

## 7. PIV

Peak inverse voltage (PIV) is the maximum reverse voltage the diode must withstand in the ideal half-wave circuit:

$$\boxed{\text{PIV}=V_m}$$

A practical design must use a suitable diode rating and account for circuit conditions.

## 8. Worked example

An ideal half-wave rectifier has input peak voltage 20 V and load resistance 100 Ω.

$$V_{DC}=\frac{20}{\pi}=6.37\text{ V}$$

$$V_{rms}=\frac{20}{2}=10\text{ V}$$

$$I_m=\frac{20}{100}=0.2\text{ A}$$

$$I_{DC}=\frac{0.2}{\pi}=0.0637\text{ A}=63.7\text{ mA}$$

## 9. Limitations

- Uses only one half-cycle.
- Average output is relatively low.
- Ripple is relatively high.
- Filtering is needed when a smoother DC output is required.

## 10. Practice questions

1. An ideal half-wave rectifier has $V_m=30$ V. Find $V_{DC}$. **Answer:** $30/\pi=9.55$ V.
2. Find RMS output for the same circuit. **Answer:** 15 V.
3. If $f=50$ Hz, find ripple frequency. **Answer:** 50 Hz.
4. If peak input is 12 V, find PIV. **Answer:** 12 V.
5. Does a half-wave rectifier use both half-cycles? **Answer:** No, only one.

**Quick revision:** $V_{DC}=V_m/\pi$; $V_{rms}=V_m/2$; PIV $=V_m$; ripple frequency $=f$. These formulas assume an ideal diode and sinusoidal input.