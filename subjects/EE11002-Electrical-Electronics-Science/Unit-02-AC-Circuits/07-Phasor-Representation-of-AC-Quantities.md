# Lesson 07 — Phasor Representation of AC Quantities

## 1. Why do we need phasors?

An AC voltage or current changes continuously with time. Solving every circuit equation using sine functions can become lengthy.

A **phasor** represents a sinusoidal quantity by its magnitude and phase angle. It lets us solve steady-state AC circuits using algebra and complex numbers instead of repeatedly manipulating time-domain sine waves.

Phasor analysis applies to sinusoidal quantities of the **same frequency** in a linear circuit under steady-state conditions.

## 2. From a sine wave to a phasor

Consider:

$$v(t)=V_m\sin(\omega t+\phi)$$

Its RMS phasor representation, using a sine-reference convention, is:

$$\mathbf V=V_{\text{rms}}\angle\phi$$

where:

$$V_{\text{rms}}=\frac{V_m}{\sqrt2}$$

The phasor stores the RMS magnitude and phase angle. The common factor and time variation are understood.

**Important:** Many textbooks define phasors using cosine as the reference. Either convention works, but do not mix sine-reference and cosine-reference angles in the same calculation.

### Example 1

Given:

$$v(t)=100\sin(314t+30^\circ)\text{ V}$$

Peak voltage is 100 V, so:

$$V_{\text{rms}}=\frac{100}{\sqrt2}=70.71\text{ V}$$

The RMS phasor is:

$$\mathbf V=70.71\angle30^\circ\text{ V}$$

## 3. Phasors as rotating vectors

Imagine a vector rotating anticlockwise at angular speed $\omega$. Its projection on a reference axis produces a sinusoidal variation.

- Vector length represents the magnitude.
- Initial angular position represents phase.
- Angular speed represents angular frequency.

For circuit calculations, we normally use the fixed phasor diagram rather than track the rotating vector at every instant.

## 4. Rectangular and polar forms

A phasor can be written in two equivalent forms.

**Polar form:**

$$\mathbf V=V\angle\theta$$

**Rectangular form:**

$$\mathbf V=a+jb$$

Here, $j=\sqrt{-1}$, $a$ is the real part and $b$ is the imaginary part.

Conversion from polar to rectangular:

$$a=V\cos\theta,\qquad b=V\sin\theta$$

Conversion from rectangular to polar:

$$V=\sqrt{a^2+b^2}$$

$$\theta=\tan^{-1}\left(\frac{b}{a}\right)$$

Use the correct quadrant when determining the angle.

### Example 2 — Polar to rectangular

Convert $\mathbf V=10\angle30^\circ$ into rectangular form.

$$a=10\cos30^\circ=8.66$$

$$b=10\sin30^\circ=5$$

Therefore:

$$\boxed{\mathbf V=8.66+j5}$$

### Example 3 — Rectangular to polar

Convert $\mathbf I=3+j4$ into polar form.

Magnitude:

$$I=\sqrt{3^2+4^2}=5$$

Angle:

$$\theta=\tan^{-1}(4/3)=53.13^\circ$$

Therefore:

$$\boxed{\mathbf I=5\angle53.13^\circ}$$

## 5. Addition and subtraction of phasors

For addition or subtraction, rectangular form is usually easiest.

Suppose:

$$\mathbf V_1=4+j3,\qquad \mathbf V_2=2-j1$$

Then:

$$\mathbf V_1+\mathbf V_2=(4+2)+j(3-1)$$

$$\boxed{\mathbf V_1+\mathbf V_2=6+j2}$$

For subtraction:

$$\mathbf V_1-\mathbf V_2=(4-2)+j(3+1)=2+j4$$

Do not directly add polar magnitudes unless the phasors have the same angle.

## 6. Multiplication and division

For polar-form phasors:

- Multiply magnitudes and add angles.
- Divide magnitudes and subtract angles.

$$A\angle\alpha\times B\angle\beta=AB\angle(\alpha+\beta)$$

$$\frac{A\angle\alpha}{B\angle\beta}=\frac AB\angle(\alpha-\beta)$$

### Example 4

$$\frac{20\angle60^\circ}{4\angle10^\circ}$$

$$=5\angle(60^\circ-10^\circ)$$

$$\boxed{5\angle50^\circ}$$

## 7. Lead and lag in phasor diagrams

Take voltage as the reference:

$$\mathbf V=V\angle0^\circ$$

If current is:

$$\mathbf I=I\angle-30^\circ$$

current lags voltage by $30^\circ$.

If current is:

$$\mathbf I=I\angle+30^\circ$$

current leads voltage by $30^\circ$.

The sign of the phase angle is meaningful only after the reference quantity and convention have been stated.

## 8. Practice questions

1. Convert $20\angle0^\circ$ into rectangular form.
2. Convert $8\angle90^\circ$ into rectangular form.
3. Convert $-3+j3$ into polar form.
4. Add $5+j2$ and $1-j4$.
5. Subtract $2-j3$ from $7+j1$.
6. Evaluate $(6\angle40^\circ)(2\angle15^\circ)$.
7. Evaluate $(12\angle70^\circ)/(3\angle25^\circ)$.
8. A voltage phasor is $100\angle0^\circ$ V and current is $5\angle-36.87^\circ$ A. State which quantity leads and by how much.

## 9. Answers

1. $20+j0$.
2. $j8$.
3. $4.243\angle135^\circ$.
4. $6-j2$.
5. $5+j4$.
6. $12\angle55^\circ$.
7. $4\angle45^\circ$.
8. Voltage leads current by $36.87^\circ$; equivalently, current lags voltage by $36.87^\circ$.

## 10. Quick revision

- A phasor represents magnitude and phase of a sinusoid.
- This lesson uses RMS magnitudes and a sine-reference convention.
- Polar form is convenient for multiplication and division.
- Rectangular form is convenient for addition and subtraction.
- Always state the reference before saying lead or lag.

**Next:** How resistors, inductors and capacitors behave when connected to AC.
