# Lesson 55 — Diodes and Rectifiers: Advanced Exam Practice

**Level:** Challenging · **Focus:** rectifier outputs, PIV, Zener regulation, clipping

## 1. Ideal rectifier formula map

For an ideal sinusoidal input with peak \(V_m\), resistive load \(R_L\):

| Quantity | Half-wave | Full-wave |
|---|---:|---:|
| Average output | \(V_m/\pi\) | \(2V_m/\pi\) |
| RMS output | \(V_m/2\) | \(V_m/\sqrt2\) |
| Ripple frequency | \(f\) | \(2f\) |
| Maximum rectification efficiency | 40.6% | 81.2% |

For a centre-tapped full-wave rectifier, PIV per diode is \(2V_m\), where \(V_m\) is the peak voltage across one half of the secondary. For a bridge rectifier, PIV per diode is \(V_m\), the peak across the full secondary.

## 2. Worked problem A — Full-wave bridge output (5 marks)

A bridge rectifier is supplied by \(12\) V RMS AC (full secondary voltage), with ideal diodes and a resistive load. Find peak and average output.

\[
V_m=\sqrt2(12)=16.97\text{ V}
\]

\[
V_{DC}=\frac{2V_m}{\pi}=\frac{2(16.97)}{\pi}=10.80\text{ V}
\]

The ripple frequency is twice the supply frequency. In a practical bridge, two diodes conduct in each half-cycle, so their forward drops reduce the output.

## 3. Worked problem B — Zener regulator (5 marks)

A \(15\) V source feeds a \(500\,\Omega\) series resistor and a \(5\) V Zener regulator in parallel with a \(1\,k\Omega\) load. Assuming the Zener remains in regulation, find series current, load current and Zener current.

\[
I_s=\frac{15-5}{500}=20\text{ mA}
\]

\[
I_L=\frac{5}{1000}=5\text{ mA}
\]

\[
I_Z=I_s-I_L=15\text{ mA}
\]

The assumption is valid only if this current is within the Zener's allowed operating range and power rating.

## 4. Worked problem C — Rectifier load current (2 marks)

For the bridge in problem A, if \(R_L=100\,\Omega\), the ideal average load current is:

\[
I_{DC}=\frac{V_{DC}}{R_L}=\frac{10.80}{100}=0.108\text{ A}
\]

## 5. Exam practice

**Q1 (2 marks).** A full-wave rectifier is supplied at 60 Hz. Find ripple frequency.  
**Answer:** \(120\) Hz.

**Q2 (5 marks).** A 10 V peak ideal half-wave rectifier feeds \(50\,\Omega\). Find average output voltage and average load current.  
**Answer:** \(V_{DC}=10/\pi=3.183\) V; \(I_{DC}=3.183/50=63.7\) mA.

**Q3 (5 marks).** Distinguish a clipper from a clamper.  
**Answer:** A clipper limits portions of a waveform beyond a threshold; a clamper shifts the waveform's DC level while ideally preserving its peak-to-peak value.

## Common traps

- Using RMS input where the formula requires peak voltage.
- Applying centre-tapped PIV to a bridge.
- Assuming a Zener regulates without checking current and power limits.
- Forgetting that a bridge has two conducting diode drops in its practical current path.
