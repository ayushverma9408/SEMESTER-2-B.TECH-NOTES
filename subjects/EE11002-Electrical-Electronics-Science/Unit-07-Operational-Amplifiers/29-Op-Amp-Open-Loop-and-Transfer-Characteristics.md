# Lesson 29 — Op-Amp Open-Loop and Transfer Characteristics

## 1. Open-loop operation

Open-loop means there is no feedback path from output to input. The idealized relation is:

$$V_o=A_{OL}V_d$$

where:

$$V_d=V_+-V_-$$

Since $A_{OL}$ is very large, even a small differential input can demand an output voltage beyond the available supply range.

## 2. Transfer characteristic

A transfer characteristic plots output voltage $V_o$ against differential input voltage $V_d$.

It has three broad regions:

1. **Positive saturation:** sufficiently positive $V_d$ drives output towards the positive limit.
2. **Linear region:** for a very small range around zero, output changes approximately as $A_{OL}V_d$.
3. **Negative saturation:** sufficiently negative $V_d$ drives output towards the negative limit.

For an ideal op-amp with unlimited output, the linear relation would continue indefinitely. A real op-amp is limited by its supply and output stage.

## 3. Comparator action

An op-amp without negative feedback can be used as a comparator:
- If $V_+>V_-$, output tends towards positive saturation.
- If $V_+<V_-$, output tends towards negative saturation.

The actual output levels depend on the device and supply arrangement.

## 4. Why negative feedback is used for amplifiers

Open-loop gain is too large and sensitive for most predictable linear amplification tasks. Negative feedback reduces the closed-loop gain and makes it depend mainly on external components.

For a stable linear negative-feedback circuit, the virtual-short approximation is useful. It must not be applied blindly when the output is saturated or feedback is positive.

## 5. Worked example

Suppose an op-amp has open-loop gain $A_{OL}=100,000$ and differential input $V_d=20\ \mu$V.

Ideal linear calculation:

$$V_o=100000(20\times10^{-6})=2\text{ V}$$

This 2 V result is possible only if it lies within the actual output swing limits and the device remains in its linear region.

If the calculated output exceeds the available swing, the output saturates instead.

## 6. Common exam distinction

| Open-loop | Closed-loop with negative feedback |
|---|---|
| No feedback path | Output is fed back to input |
| Very high gain | Controlled gain |
| Often used as comparator | Commonly used as linear amplifier |
| Output easily saturates | Linear operation can be maintained within limits |

## 7. Practice questions

1. Define differential input voltage. **Answer:** $V_d=V_+-V_-$.
2. What is the open-loop output relation? **Answer:** $V_o=A_{OL}V_d$, before output limiting.
3. What happens when $V_d$ is sufficiently positive? **Answer:** Output approaches positive saturation.
4. What is a common open-loop application? **Answer:** Comparator.
5. Why is negative feedback used? **Answer:** To obtain a controlled, stable closed-loop gain.
6. Can the output exceed the supply-limited swing? **Answer:** No.

**Quick revision:** Open-loop gain is very high; transfer curve has positive saturation, a narrow linear region and negative saturation.