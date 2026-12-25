# Experiment 6 — Positive and Negative Clipper and Clamper Circuits

## Aim
To study and design positive and negative diode clipper and clamper circuits and observe their effect on an input waveform.

## Apparatus
Low-voltage function generator, oscilloscope, suitable diodes, resistors, capacitors, breadboard and leads. Use only instructor-approved low-voltage signals.

## Theory

### Clippers
A clipper limits a portion of a waveform without ideally shifting the remaining waveform vertically. A diode’s orientation determines which polarity is clipped. A biased clipper uses a DC reference to set a clipping threshold.

- In this guide, **positive clipper** means the positive portion is limited, and **negative clipper** means the negative portion is limited.
- Some textbooks and lab sheets name a clipper by diode orientation or by the half-cycle passed, so naming conventions can differ. For your record, state explicitly which half-cycle is removed and follow the exact instructor circuit.
- Practical silicon diode transitions are not perfectly ideal; the forward drop and load affect the observed clipping level.

### Clampers
A clamper shifts a waveform’s DC level while ideally preserving its peak-to-peak value. It uses a diode-capacitor-resistor network. The capacitor charges during one part of the cycle and retains charge approximately over the other part.

For effective clamping, the discharge time constant should be large compared with the input period:
\[
RC\gg T.
\]
The diode orientation determines whether the waveform is shifted upward (positive clamper) or downward (negative clamper). A practical clamper’s shift is affected by diode drop and component loading.

## Circuit concept
Use the circuit diagrams supplied by the instructor or textbook: a series/shunt diode clipper for each polarity and a diode-capacitor-resistor clamper for each polarity. Mark input and output reference grounds and diode anode/cathode clearly before wiring.

## Procedure
1. Set a low-amplitude, low-frequency sine wave within the trainer’s permitted limits.
2. Observe and record the input waveform before connecting the test circuit.
3. With the source OFF, assemble the positive clipper as per the approved circuit diagram; obtain a wiring check.
4. Apply the signal and observe input/output simultaneously. Record clipping level and waveform shape.
5. Switch OFF and reconfigure for the negative clipper; repeat.
6. Switch OFF and assemble the positive clamper; verify capacitor polarity if an electrolytic capacitor is used.
7. Observe the DC shift and compare input/output peak-to-peak values.
8. Repeat for the negative clamper. Switch off equipment and discharge capacitors only by the approved lab method.

## Observation table

| Circuit | Input \(V_{pp}\) | Output \(V_{pp}\) | Positive peak | Negative peak | Observed effect |
|---|---:|---:|---:|---:|---|
| Positive clipper | | | | | |
| Negative clipper | | | | | |
| Positive clamper | | | | | |
| Negative clamper | | | | | |

## Expected waveforms
- Clipper: one side of the waveform is limited near a threshold; the other side is comparatively unchanged.
- Clamper: the waveform is shifted in DC level; ideally its peak-to-peak amplitude remains approximately unchanged.

## Precautions and common errors
- Use only low-voltage signal-generator outputs, not mains.
- Check diode direction and ground reference before powering.
- Observe electrolytic capacitor polarity and voltage rating.
- Use an appropriate oscilloscope probe setting and avoid grounding errors.
- Allow for the real diode forward drop; do not expect ideal zero-volt switching.

## Viva questions
1. What is a clipper circuit?
2. What is a clamper circuit?
3. How does diode orientation affect clipping?
4. What is the role of the capacitor in a clamper?
5. Why should \(RC\) be large compared with the signal period?
6. Does a clamper ideally change peak-to-peak voltage?
7. What is the difference between an unbiased and biased clipper?

## Result
The four circuits were studied and their output waveforms recorded. State the observed clipping thresholds and DC shifts from actual oscilloscope readings.

## Circuit and waveform illustrations

These are idealized functional sketches. Diode orientation, series/shunt placement, bias source and output reference determine the exact circuit. Use the instructor's schematic for construction.

**Clipper concept:** the diode network limits one side of the input waveform.

```text
Input sine:       /‾\\      /‾\\
                 /   \\    /   \\
 0 ─────────────/─────\\──/─────\\────
               /       \\/       \\

Positive clipped output (illustrative):
              ────────      ────────
             /        \\    /        \\
 0 ─────────/──────────\\──/──────────\\─
```

The flat top represents a positive limiting level. A negative clipper produces the corresponding limitation on the negative side. A biased clipper sets the limiting level using its reference source; a real diode introduces a forward-voltage drop.

**Clamper concept:** a clamper shifts a waveform vertically rather than intentionally cutting off a portion.

Input (centered around zero):
```text
       /\        /\
      /  \      /  \
─────/────\────/────\────
    /      \__/      \__
```

Positive clamper (idealized upward shift; negative peaks near zero):
```text
        /\        /\
       /  \      /  \
______/────\____/────\____  reference
     (waveform is shifted upward)
```

A negative clamper shifts the waveform downward instead. The exact clamp level depends on diode orientation, diode drop, capacitor charge, load and the \(RC/T\) ratio.
