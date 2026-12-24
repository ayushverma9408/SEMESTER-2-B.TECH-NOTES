# Lesson 06 — AC Fundamentals and Sinusoidal Waveforms

## 1. Why do we study AC?

In a direct-current (DC) circuit, the current has a constant direction. In an alternating-current (AC) circuit, the current periodically changes its magnitude and direction.

A common AC voltage is sinusoidal:

$$v(t)=V_m\sin(\omega t+\phi)$$

The voltage rises, falls, crosses zero, becomes negative, and repeats the same pattern.

**Where is AC used?** Electrical power systems, household supply, transformers, motors, and many electronic circuits use AC.

## 2. Understanding a sinusoidal waveform

Consider the general expression:

$$x(t)=X_m\sin(\omega t+\phi)$$

| Symbol | Meaning | Unit |
|---|---|---|
| $x(t)$ | Instantaneous value at time $t$ | V or A, depending on quantity |
| $X_m$ | Maximum (peak) value | Same as $x$ |
| $t$ | Time | second (s) |
| $\omega$ | Angular frequency | rad/s |
| $\phi$ | Initial phase angle | radian or degree |

For voltage, write $v(t)=V_m\sin(\omega t+\phi)$; for current, write $i(t)=I_m\sin(\omega t+\phi)$.

### One complete cycle

A cycle is one complete repetition of the waveform. For a sine wave, it includes:

1. Zero crossing in the positive direction.
2. Positive peak.
3. Zero crossing in the negative direction.
4. Negative peak.
5. Return to the starting point.

A sine wave completes one cycle in $360^\circ$ or $2\pi$ radians.

\`\`\`text
       +Xm       positive peak
         |          /\
         |         /  \
 zero ---+--------/----\----------/----\----> time
         |       /      \        /      \
         |      /        \      /
       -Xm                \____/
                       negative peak

         <------ one complete cycle ------>
\`\`\`

The sketch is conceptual: the horizontal axis is time and the vertical axis is the instantaneous value.

## 3. Time period and frequency

**Time period ($T$):** Time required to complete one cycle.

**Frequency ($f$):** Number of complete cycles per second.

Their relationship is:

$$f=\frac{1}{T} \qquad T=\frac{1}{f}$$

- Frequency is measured in hertz (Hz).
- Time period is measured in seconds (s).
- Higher frequency means more cycles occur in each second, so the time period is smaller.

### Example 1 — Finding time period

An AC source has frequency $f=50$ Hz. Find its time period.

**Step 1: Write the relation.**

$$T=\frac{1}{f}$$

**Step 2: Substitute.**

$$T=\frac{1}{50}=0.02\text{ s}$$

**Answer:** $T=0.02$ s $=20$ ms. The waveform completes 50 cycles in one second.

### Example 2 — Finding frequency

A waveform completes one cycle in $5$ ms. Find its frequency.

Convert milliseconds into seconds:

$$T=5\times10^{-3}\text{ s}=0.005\text{ s}$$

Then:

$$f=\frac{1}{0.005}=200\text{ Hz}$$

**Answer:** $200$ Hz.

## 4. Angular frequency

Angular frequency tells us how quickly the phase angle changes with time.

$$\omega=2\pi f=\frac{2\pi}{T}$$

Its unit is rad/s.

For a 50 Hz waveform:

$$\omega=2\pi(50)=100\pi\text{ rad/s}$$

$$\omega\approx314.16\text{ rad/s}$$

**Important distinction:**

- $f$ counts cycles per second.
- $\omega$ measures angular progression in radians per second.
- One cycle corresponds to $2\pi$ radians.

## 5. Instantaneous value, peak value and peak-to-peak value

For:

$$v(t)=V_m\sin(\omega t)$$

- **Instantaneous value:** Value of voltage at a particular instant, such as $v(2\text{ ms})$.
- **Peak value ($V_m$):** Maximum magnitude reached by the waveform.
- **Positive peak:** $+V_m$.
- **Negative peak:** $-V_m$.
- **Peak-to-peak value ($V_{pp}$):** Difference between positive and negative peaks.

For a symmetrical sine wave:

$$V_{pp}=V_m-(-V_m)=2V_m$$

Therefore:

$$V_m=\frac{V_{pp}}{2}$$

The same definitions apply to current, using $I_m$ and $I_{pp}$.

### Example 3 — Peak and peak-to-peak values

A sinusoidal voltage has a peak value of $100$ V.

$$V_{pp}=2V_m=2(100)=200\text{ V}$$

Its negative peak is $-100$ V, not zero.

## 6. Phase and phase difference

The phase describes the angular position of a sinusoidal quantity within its cycle.

For:

$$v(t)=V_m\sin(\omega t+\phi)$$

$\phi$ is the phase angle at $t=0$.

Compare two signals:

$$v_1(t)=V_m\sin(\omega t)$$

$$v_2(t)=V_m\sin(\omega t+30^\circ)$$

The second signal reaches each corresponding point earlier. It **leads** the first by $30^\circ$.

If instead:

$$v_2(t)=V_m\sin(\omega t-30^\circ)$$

the second signal **lags** the first by $30^\circ$.

### Convert phase difference into time difference

For two signals of the same frequency:

$$\Delta t=\frac{\Delta\phi}{360^\circ}T$$

Use the absolute phase difference to calculate the magnitude of the time shift. State separately which signal leads or lags.

### Example 4 — Time shift

Two same-frequency signals differ in phase by $60^\circ$. Their frequency is $50$ Hz. Find the time shift.

First:

$$T=\frac{1}{50}=0.02\text{ s}=20\text{ ms}$$

Then:

$$\Delta t=\frac{60^\circ}{360^\circ}\times20=3.33\text{ ms}$$

**Answer:** The magnitude of the time shift is approximately $3.33$ ms.

## 7. Average value of a sine wave

The average value depends on the interval over which the average is calculated.

### Average over one complete cycle

For a pure sine wave, the positive and negative half-cycles cancel:

$$V_{\text{avg, full}}=0$$

This does **not** mean the voltage is always zero. It means its signed average over a complete cycle is zero.

### Average over one positive half-cycle

For a sine wave with peak value $V_m$:

$$V_{\text{avg, half}}=\frac{1}{\pi}\int_0^\pi V_m\sin\theta\,d\theta$$

Evaluating:

$$V_{\text{avg, half}}=\frac{V_m}{\pi}[-\cos\theta]_0^\pi$$

$$V_{\text{avg, half}}=\frac{2V_m}{\pi}$$

Therefore:

$$V_{\text{avg, half}}\approx0.637V_m$$

This is also the average of the **full-wave-rectified** sine wave over a complete cycle, because rectification makes both half-cycles positive.

For current:

$$I_{\text{avg, half}}=\frac{2I_m}{\pi}\approx0.637I_m$$

**Exam caution:** Do not confuse the average over a complete unrectified cycle (zero) with the average over a positive half-cycle ( $0.637V_m$ ).

## 8. RMS value of a sine wave

RMS means **root mean square**. It is the square root of the average of the squared instantaneous values over one complete cycle.

For voltage:

$$V_{\text{rms}}=\sqrt{\frac{1}{T}\int_0^T v^2(t)\,dt}$$

For a sine wave, $v(t)=V_m\sin(\omega t)$:

$$V_{\text{rms}}=V_m\sqrt{\frac{1}{T}\int_0^T\sin^2(\omega t)\,dt}$$

The average value of $\sin^2$ over a complete cycle is $1/2$. Hence:

$$V_{\text{rms}}=\frac{V_m}{\sqrt{2}}\approx0.707V_m$$

Similarly:

$$I_{\text{rms}}=\frac{I_m}{\sqrt{2}}\approx0.707I_m$$

**Physical meaning:** RMS is the equivalent DC value that would produce the same average heating effect in a resistor.

### Example 5 — RMS and peak values

A sinusoidal voltage has peak value $V_m=325$ V. Find its RMS value.

$$V_{\text{rms}}=\frac{325}{\sqrt{2}}$$

$$V_{\text{rms}}\approx229.81\text{ V}$$

**Answer:** Approximately $230$ V RMS.

## 9. Formula summary

| Quantity | Formula |
|---|---|
| Time period | $T=1/f$ |
| Frequency | $f=1/T$ |
| Angular frequency | $\omega=2\pi f=2\pi/T$ |
| Sinusoidal voltage | $v(t)=V_m\sin(\omega t+\phi)$ |
| Peak-to-peak voltage | $V_{pp}=2V_m$ |
| Phase time shift | $\Delta t=(\Delta\phi/360^\circ)T$ |
| Full-cycle signed average | $V_{\text{avg}}=0$ |
| Positive-half-cycle average | $V_{\text{avg}}=2V_m/\pi$ |
| Sine-wave RMS voltage | $V_{\text{rms}}=V_m/\sqrt{2}$ |
| Sine-wave RMS current | $I_{\text{rms}}=I_m/\sqrt{2}$ |

## 10. Common mistakes to avoid

1. Using milliseconds directly in $T=1/f$ without converting to seconds.
2. Confusing frequency (Hz) with angular frequency (rad/s).
3. Writing peak-to-peak value as $V_m$ instead of $2V_m$ for a symmetrical sine wave.
4. Claiming the average of a sine wave is always $0.637V_m$; that applies to a positive half-cycle or a full-wave-rectified cycle.
5. Confusing average value with RMS value.
6. Calling a signal a lead or lag without comparing it against a reference signal.
7. Forgetting that the RMS formula $V_m/\sqrt{2}$ applies to a sinusoidal waveform, not automatically to every periodic waveform.

## 11. Practice questions

Try these before checking the answers.

### Basic

1. Define frequency and time period.
2. What is the angular frequency of a 25 Hz sinusoidal source?
3. A sine wave has a peak voltage of 80 V. Find its peak-to-peak voltage.
4. What is the signed average value of a pure sine wave over one complete cycle?

### Numerical

5. An AC voltage has a frequency of 400 Hz. Find its time period in milliseconds.
6. A sinusoidal current has peak value 14.14 A. Find its RMS value.
7. A sinusoidal voltage has RMS value 100 V. Find its peak value.
8. Two same-frequency waveforms have a phase difference of $90^\circ$ and frequency 50 Hz. Find the time shift.

### Conceptual / exam-level

9. Explain why the average of a sine wave over a full cycle is zero but its RMS value is not zero.
10. What is the difference between peak value and RMS value? Explain the physical significance of RMS.
11. A sinusoidal voltage is $v(t)=100\sin(100\pi t+30^\circ)$ V. Identify its peak value, angular frequency, frequency, time period and initial phase.
12. Explain the meaning of one signal leading another by $45^\circ$.

## 12. Answers for self-check

1. Frequency is cycles per second; time period is the time for one cycle.
2. $\omega=2\pi(25)=50\pi\approx157.08$ rad/s.
3. $V_{pp}=2(80)=160$ V.
4. Zero.
5. $T=1/400=0.0025$ s $=2.5$ ms.
6. $I_{\text{rms}}=14.14/\sqrt{2}\approx10$ A.
7. $V_m=100\sqrt{2}\approx141.42$ V.
8. $T=1/50=20$ ms; $\Delta t=(90/360)(20)=5$ ms.
9. Positive and negative signed areas cancel in the average. Squaring makes both halves non-negative, so the mean square and its square root are positive.
10. Peak is the maximum instantaneous magnitude. RMS is the equivalent DC value for the same average resistive heating effect.
11. $V_m=100$ V; $\omega=100\pi$ rad/s; $f=\omega/(2\pi)=50$ Hz; $T=1/50=0.02$ s; $\phi=+30^\circ$.
12. The leading signal reaches corresponding phase points earlier by $45^\circ$; at 50 Hz this corresponds to $2.5$ ms.

## 13. Quick revision

- One cycle = $360^\circ=2\pi$ radians.
- $f=1/T$ and $\omega=2\pi f$.
- A symmetrical sine wave has $V_{pp}=2V_m$.
- Full-cycle signed average = zero.
- Half-cycle average = $0.637V_m$.
- RMS value = $0.707V_m$.
- Lead means earlier; lag means later.

**Next lesson:** Phasor representation — converting sinusoidal quantities into a form that makes AC circuit calculations easier.
