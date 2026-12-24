# Lesson 24 — Diode Clippers and Clampers

## 1. Why use clipper and clamper circuits?

Both circuits use diodes to modify waveforms, but they perform different jobs.

- **Clipper:** removes or limits a portion of a waveform above or below a selected level.
- **Clamper:** shifts the waveform's DC level while ideally preserving its peak-to-peak value.

## 2. Clippers

A clipper is also called a limiter. It prevents the output from exceeding a chosen voltage range.

### Positive clipper

A positive clipper removes or limits the positive portion of the input waveform, depending on diode orientation and reference level.

### Negative clipper

A negative clipper removes or limits the negative portion.

### Biased clipper

A DC source can be added to set a clipping threshold other than zero. In an ideal-diode model, the threshold is set by the reference source. In a practical silicon circuit, account for the diode forward drop and the exact polarity/orientation.

**Key point:** The diode's orientation and bias polarity determine which part is clipped. Always draw the circuit and identify the ON/OFF interval rather than memorizing a waveform without its circuit.

## 3. Clampers

A clamper typically uses a diode, capacitor and resistor. It shifts the entire waveform up or down.

- **Positive clamper:** shifts the waveform upward so its negative peak is clamped near the reference level (for an ideal diode, near 0 V).
- **Negative clamper:** shifts the waveform downward so its positive peak is clamped near the reference level.

The capacitor charges during one part of the cycle and retains much of its charge during the other part. For effective clamping, the time constant $RC$ is usually chosen much larger than the input period $T$:

$$RC\gg T$$

This reduces capacitor discharge between cycles.

## 4. Ideal waveform example

Suppose the input is a sine wave varying from −5 V to +5 V (10 V peak-to-peak).

- An ideal positive clamper shifts it to approximately 0 V to +10 V.
- An ideal negative clamper shifts it to approximately −10 V to 0 V.

The peak-to-peak value remains 10 V in the ideal case. A practical diode drop and component loading cause deviations.

## 5. Clipper versus clamper

| Feature | Clipper | Clamper |
|---|---|---|
| Main action | Cuts off part of waveform | Shifts DC level |
| Peak-to-peak value | Usually changes | Ideally unchanged |
| Main components | Diode and resistors/reference | Diode, capacitor and resistor |
| Application | Overvoltage limiting, wave shaping | DC restoration, level shifting |

## 6. How to analyze a circuit

1. Mark input polarity and diode anode/cathode.
2. Consider the positive and negative input intervals separately.
3. Assume the diode ON and OFF in each interval.
4. Replace an ON ideal diode by a short and an OFF diode by an open.
5. Apply KVL/KCL to find the output.
6. Check that each assumed state is consistent.

For a clamper, also track capacitor polarity and its approximate charge from one interval to the next.

## 7. Practice questions

1. What does a clipper do? **Answer:** Limits/removes part of a waveform.
2. What does a clamper do? **Answer:** Shifts the DC level of a waveform.
3. Which circuit normally includes a capacitor for level shifting? **Answer:** Clamper.
4. For effective clamping, how should $RC$ compare with period $T$? **Answer:** $RC$ should be much greater than $T$.
5. An input varies from −3 V to +3 V. What is its peak-to-peak value? **Answer:** 6 V; ideal clamping shifts its range without changing this value.
6. Why should circuit orientation be checked before drawing a clipper output? **Answer:** Diode direction and bias determine the clipped interval and level.

**Quick revision:** Clipper = cuts; clamper = shifts. Do not infer the output waveform without checking diode orientation and reference polarity.