# Lesson 32 — Op-Amp Integrator and Differentiator

## 1. Integrator: what does it do?

An ideal inverting integrator uses an input resistor $R$ and a feedback capacitor $C$. Its output is proportional to the negative time integral of the input.

Using the virtual-ground approximation, input current is:

$$i=\frac{V_{in}}{R}$$

The same current flows through the feedback capacitor. With the inverting configuration:

$$\boxed{V_o(t)=-\frac{1}{RC}\int V_{in}(t)\,dt+V_o(t_0)}$$

The constant term depends on the initial capacitor voltage.

For a constant positive input, the ideal output is a negative-going ramp.

## 2. Integrator example

An ideal integrator has $R=100$ kΩ, $C=0.1\ \mu$F and a constant input of 1 V. Assume zero initial output.

$$RC=(100000)(0.1\times10^{-6})=0.01\text{ s}$$

Output slope:

$$\frac{dV_o}{dt}=-\frac{V_{in}}{RC}=-\frac{1}{0.01}=-100\text{ V/s}$$

After 5 ms:

$$V_o=-100(0.005)=-0.5\text{ V}$$

## 3. Differentiator: what does it do?

An ideal inverting differentiator uses a capacitor at the input and a resistor in the feedback path. Its output is proportional to the negative derivative of the input:

$$\boxed{V_o=-RC\frac{dV_{in}}{dt}}$$

A constant input produces zero ideal output after transients. A ramp input produces a constant output.

## 4. Differentiator example

Let $R=10$ kΩ, $C=0.01\ \mu$F and input ramp slope be $2$ V/ms.

$$RC=(10000)(0.01\times10^{-6})=10^{-4}\text{ s}$$

Convert slope:

$$2\text{ V/ms}=2000\text{ V/s}$$

Then:

$$V_o=-(10^{-4})(2000)=-0.2\text{ V}$$

## 5. Practical limitations

Ideal integrators and differentiators can amplify offsets, noise or unwanted frequency components. Practical circuits add resistors/capacitors to limit low- or high-frequency gain and improve stability. Real op-amps also have finite bandwidth and slew rate.

## 6. Compare the circuits

| Integrator | Differentiator |
|---|---|
| Input resistor, feedback capacitor | Input capacitor, feedback resistor |
| Output proportional to integral | Output proportional to derivative |
| Constant input gives ramp output | Ramp input gives constant output |
| Ideal formula: $-1/(RC)\int V_{in}dt$ | Ideal formula: $-RC\,dV_{in}/dt$ |

## 7. Practice questions

1. Write the ideal integrator equation. **Answer:** $V_o=-(1/RC)\int V_{in}dt$ plus initial-condition term.
2. Write the ideal differentiator equation. **Answer:** $V_o=-RC\,dV_{in}/dt$.
3. What does a constant input produce in an ideal integrator? **Answer:** A ramp.
4. What does a constant input produce in an ideal differentiator after transients? **Answer:** Zero.
5. Why are practical differentiators frequency-limited? **Answer:** To reduce high-frequency noise amplification and improve stability.

**Quick revision:** Integrator accumulates; differentiator responds to rate of change. Track units carefully: $RC$ is measured in seconds.