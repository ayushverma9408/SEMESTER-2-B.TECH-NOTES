# Lesson 08 — Belt Friction and the Capstan Relation

> **Problem-solving focus:** Belt friction is a distributed-contact problem. The tension is not generally the same on the tight and slack sides when the belt is about to slip.

## 1. Where belt friction appears

A belt wrapped around a pulley transmits force through friction between the belt and pulley surface.

Applications include:
- Belt drives in machines.
- Conveyor systems.
- Rope wrapped around a post.
- Capstan winches used to control a rope under tension.

The side with larger tension is called the **tight side**. The side with smaller tension is called the **slack side**.

Let:
- $T_1$ = tight-side tension.
- $T_2$ = slack-side tension.
- $\mu$ = coefficient of friction.
- $\theta$ = angle of contact or wrap angle, measured in radians.

## 2. Capstan equation

For a flexible belt or rope on the verge of sliding around a fixed cylinder, the limiting tension ratio is:

$$\frac{T_1}{T_2}=e^{\mu\theta}$$

This is called the **capstan equation** or belt-friction relation.

Equivalently:

$$T_1=T_2e^{\mu\theta}$$

The equation assumes:
- The belt is flexible and in contact with a cylindrical surface.
- The coefficient of friction is constant over the contact.
- The belt is at impending slip (limiting condition).
- The wrap angle is expressed in radians.

If the belt is not at impending slip, the equality is not automatically valid; the tension ratio must remain within the friction limit for static contact.

## 3. Why does the tension change around the pulley?

Consider a very small belt element in contact with the pulley. The tension on one side differs slightly from the tension on the other side. Friction on that small element balances the difference.

Summing the equilibrium of many small elements around the contact arc leads to:

$$\frac{dT}{T}=\mu\,d\theta$$

Integrating from slack side to tight side:

$$\int_{T_2}^{T_1}\frac{dT}{T}=\mu\int_0^\theta d\theta$$

$$\ln\left(\frac{T_1}{T_2}\right)=\mu\theta$$

Taking exponentials gives:

$$\frac{T_1}{T_2}=e^{\mu\theta}$$

The derivation explains why the wrap angle must be in radians.

## 4. Convert wrap angle to radians

Common conversions:

| Wrap angle | Radians |
|---|---:|
| $90^\circ$ | $\pi/2$ |
| $180^\circ$ | $\pi$ |
| $270^\circ$ | $3\pi/2$ |
| $360^\circ$ | $2\pi$ |

Always convert degrees to radians before using the capstan equation.

## 5. Worked problem 1 — Find the tight-side tension

A rope wraps through $180^\circ$ around a fixed post. The coefficient of friction is 0.25 and the slack-side tension is 100 N. Find the maximum tight-side tension before slipping.

Convert angle:

$$\theta=180^\circ=\pi\text{ rad}$$

Use:

$$T_1=T_2e^{\mu\theta}$$

$$T_1=100e^{0.25\pi}$$

$$T_1\approx219.3\text{ N}$$

## 6. Worked problem 2 — Find the minimum coefficient of friction

A belt wraps through $240^\circ$ around a pulley. The tight-side tension is 600 N and the slack-side tension is 300 N. Find the minimum coefficient of friction required at impending slip.

Convert:

$$\theta=240^\circ\left(\frac{\pi}{180^\circ}\right)=\frac{4\pi}{3}\text{ rad}$$

Rearrange:

$$\mu=\frac{\ln(T_1/T_2)}{\theta}$$

$$\mu=\frac{\ln(600/300)}{4\pi/3}$$

$$\mu\approx0.165$$

## 7. Worked problem 3 — Find the maximum tension difference

A belt wraps around a pulley through $150^\circ$. The coefficient of friction is 0.30 and the slack-side tension is 80 N. Find the tight-side tension at impending slip and the tension difference.

Convert:

$$\theta=150^\circ\frac{\pi}{180^\circ}=\frac{5\pi}{6}$$

Tight-side tension:

$$T_1=80e^{0.30(5\pi/6)}$$

$$T_1\approx175.1\text{ N}$$

Tension difference:

$$T_1-T_2=175.1-80=95.1\text{ N}$$

## 8. Power transmitted by a belt

If the belt speed is $v$ m/s, the power transmitted is:

$$P=(T_1-T_2)v$$

Here, $P$ is in watts when tension is in newtons and speed is in metres per second.

This formula represents the net work transfer per second due to the difference in tight- and slack-side tensions.

### Worked extension

For the previous example, if belt speed is 2 m/s:

$$P=(175.1-80)(2)=190.2\text{ W}$$

## 9. Common mistakes

- Substituting degrees directly instead of radians.
- Reversing tight-side and slack-side tensions.
- Using $T_1-T_2=\mu N$; belt friction is distributed around the arc.
- Applying the equality at conditions that are not at impending slip.
- Forgetting the exponential in $e^{\mu\theta}$.
- Using the belt speed with the sum of tensions instead of their difference for transmitted power.

## 10. Challenging practice problems

### Problem A — Wrap-angle comparison

A rope has the same coefficient of friction and slack-side tension in two cases. In case 1, the wrap angle is $90^\circ$; in case 2, it is $180^\circ$. Which case permits the larger tight-side tension at impending slip?

**Answer:** The $180^\circ$ wrap. Since $T_1/T_2=e^{\mu\theta}$, increasing the wrap angle increases the limiting tension ratio.

### Problem B — Find the wrap angle

A rope has $\mu=0.20$, tight-side tension 250 N and slack-side tension 150 N at impending slip. Find the wrap angle in radians and degrees.

**Solution**

$$\theta=\frac{\ln(250/150)}{0.20}$$

$$\theta\approx2.554\text{ rad}$$

$$\theta\approx146.4^\circ$$

### Problem C — Power transmission

A belt has tight-side tension 900 N, slack-side tension 400 N and speed 3 m/s. Find the power transmitted.

**Solution**

$$P=(900-400)(3)=1500\text{ W}=1.5\text{ kW}$$

### Problem D — Conceptual

If the coefficient of friction is doubled while the wrap angle remains unchanged, does the limiting tension ratio double?

**Answer:** No. The ratio is exponential: $e^{\mu\theta}$. Doubling $\mu$ squares the original ratio, rather than simply doubling it.

## 11. Exam checklist

Before using the capstan equation, check:

1. Is the belt or rope on the verge of slipping?
2. Which side has the larger tension?
3. Is the contact angle measured correctly?
4. Have degrees been converted to radians?
5. Are the units of tension consistent?
6. If power is requested, have you used the tension difference?

---
**Next:** Unit I mixed problems, conceptual traps and a challenging mock test.
