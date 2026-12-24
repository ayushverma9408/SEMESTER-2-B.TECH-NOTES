# Lesson 16 — Transformer Construction, Types and Working Principle

## 1. Definition

A transformer is a static device that transfers AC electrical energy from one circuit to another through mutual electromagnetic induction. It can increase or decrease voltage; in an ideal transformer, frequency remains unchanged and input power equals output power.

A transformer needs changing magnetic flux. A steady DC supply does not produce the required alternating flux and can cause excessive primary current and overheating.

## 2. Main construction

- **Magnetic core:** provides a low-reluctance path for flux; usually laminated to reduce eddy-current loss.
- **Primary winding:** connected to AC input.
- **Secondary winding:** supplies the load.
- **Insulation:** electrically separates windings and core as required.

The primary and secondary are magnetically coupled through the core; they are not normally electrically connected to each other.

## 3. Working principle

AC in the primary creates alternating magnetic flux in the core. This changing flux links both windings and induces emfs according to Faraday's law. When a load is connected to the secondary, current flows and energy is transferred magnetically.

This is **mutual induction**.

## 4. Turns ratio

For an ideal transformer:

$$\boxed{\frac{V_1}{V_2}=\frac{N_1}{N_2}}$$

$V_1,V_2$ are primary and secondary RMS voltages; $N_1,N_2$ are corresponding turns.

- Step-up: $N_2>N_1$ and secondary voltage is higher.
- Step-down: $N_2<N_1$ and secondary voltage is lower.
- Isolation: approximately equal voltage magnitudes, with electrical isolation.

### Example 1

$N_1=1000$, $N_2=200$, and $V_1=230$ V.

$$V_2=230\left(\frac{200}{1000}\right)=46\text{ V}$$

## 5. Current ratio

For an ideal transformer:

$$V_1I_1=V_2I_2$$

$$\boxed{\frac{I_1}{I_2}=\frac{N_2}{N_1}}$$

Voltage and current ratios are inverse.

### Example 2

An ideal transformer reduces 200 V to 50 V. If secondary current is 4 A:

$$I_1=\frac{V_2I_2}{V_1}=\frac{50(4)}{200}=1\text{ A}$$

## 6. Types of transformers

**By voltage transformation:** step-up, step-down, isolation.

**By construction:**
- Core-type: windings placed around core limbs.
- Shell-type: core surrounds a substantial portion of windings.

**By application:** power, distribution, current transformer (CT), potential/voltage transformer (PT).

**By phase:** single-phase and three-phase.

## 7. Why laminate the core?

Alternating flux induces circulating currents in the core. These eddy currents cause heating. Thin insulated laminations increase the resistance of the current paths and reduce eddy-current loss. Suitable magnetic material also reduces hysteresis loss.

## 8. Applications

Power transmission and distribution, power supplies, electrical isolation, instrumentation and electronic equipment.

## 9. Practice and answers

1. State the transformer principle. **Answer:** Mutual induction.
2. $N_1=800$, $N_2=200$, $V_1=240$ V. Find $V_2$. **Answer:** 60 V.
3. $V_1=400$ V, $V_2=100$ V, $I_2=8$ A. Find ideal $I_1$. **Answer:** 2 A.
4. Why laminate the core? **Answer:** Reduce eddy-current loss.
5. Why is an ordinary transformer not connected to steady DC? **Answer:** DC does not create alternating flux; primary current can become excessive and cause overheating. Do not test this by applying DC to a transformer.
6. Distinguish core-type and shell-type. **Answer:** In core-type windings surround core limbs; in shell-type core surrounds much of the windings.

**Quick revision:** $V_1/V_2=N_1/N_2$; $I_1/I_2=N_2/N_1$; principle—mutual induction.