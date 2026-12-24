# Lesson 28 — Operational Amplifier Basics and Ideal Op-Amp

## 1. What is an operational amplifier?

An operational amplifier (op-amp) is a high-gain differential voltage amplifier. It has two input terminals and one output terminal:
- Non-inverting input: marked $+$.
- Inverting input: marked $-$.
- Output: $V_o$.

It amplifies the difference between its input voltages.

$$V_o=A_{OL}(V_+-V_-)$$

Here $A_{OL}$ is the open-loop voltage gain, which is very large.

## 2. Ideal op-amp assumptions

An ideal op-amp is modelled with:
1. Infinite open-loop voltage gain.
2. Infinite input resistance, so input currents are zero.
3. Zero output resistance.
4. Infinite bandwidth.
5. Infinite slew rate.
6. Zero input offset voltage.

Real op-amps only approximate these properties.

## 3. Negative feedback and the virtual-short idea

When negative feedback is applied and the amplifier operates in its linear region, the output adjusts so that:

$$V_+\approx V_-$$

This is called the **virtual short**. The inputs are nearly at the same voltage, but they are not physically connected.

Since ideal input current is zero:

$$I_+=I_-=0$$

If the non-inverting terminal is grounded, negative feedback often makes the inverting input approximately 0 V. This is called **virtual ground**.

## 4. Why open-loop operation is different

Without suitable negative feedback, the very high open-loop gain drives the output towards one of its supply limits for even a small differential input. The output then saturates rather than acting as a linear amplifier.

## 5. Supply rails and practical limits

A real op-amp requires power-supply connections. Its output cannot normally exceed the supply rails, and many devices cannot swing fully to either rail. Input common-mode range and output-current limits must also be respected.

## 6. Common applications

- Signal amplification.
- Addition and subtraction of signals.
- Integration and differentiation.
- Active filtering.
- Buffering and signal conditioning.

## 7. Worked concept check

An ideal op-amp is used with negative feedback. The non-inverting input is held at 2 V. If the circuit is operating linearly, what is the approximate inverting-input voltage?

**Answer:** $V_-\approx V_+=2$ V. This does not mean the input terminals are shorted; it is the virtual-short approximation.

## 8. Practice questions

1. How many input terminals does an op-amp have? **Answer:** Two.
2. What does an op-amp amplify? **Answer:** The difference between its input voltages.
3. What is ideal input current? **Answer:** Zero.
4. What is virtual short? **Answer:** Under linear negative feedback, the two input voltages are approximately equal.
5. Is virtual ground a physical ground connection? **Answer:** No.
6. What happens in open-loop operation for a small differential input? **Answer:** The output often saturates near a supply limit.

**Quick revision:** $V_o=A_{OL}(V_+-V_-)$; ideal input currents are zero; with linear negative feedback, $V_+\approx V_-$.