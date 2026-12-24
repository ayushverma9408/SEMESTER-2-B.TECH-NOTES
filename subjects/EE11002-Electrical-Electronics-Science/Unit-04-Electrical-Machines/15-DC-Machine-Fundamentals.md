# Lesson 15 — DC Machine Fundamentals

## 1. What is a DC machine?

A DC machine converts energy between electrical and mechanical forms.

- **DC generator:** mechanical input → electrical output.
- **DC motor:** electrical input → mechanical output.

The same basic construction can operate as either a motor or a generator.

## 2. Main parts

1. **Yoke:** outer frame, mechanical support and magnetic path.
2. **Poles and pole shoes:** carry and spread magnetic flux.
3. **Field winding:** produces the main magnetic field.
4. **Armature core:** rotating laminated core with slots.
5. **Armature winding:** conductors in which emf is induced or current flows.
6. **Commutator:** segmented copper cylinder connected to armature winding.
7. **Brushes:** provide electrical contact between rotating commutator and external circuit.
8. **Shaft and bearings:** support rotation and transmit mechanical power.

## 3. DC generator principle

Faraday's law states that emf is induced when magnetic flux linkage changes. Rotating armature conductors cut magnetic flux and an emf is induced.

Fleming's **right-hand rule** gives the induced current direction:
- Thumb: conductor motion.
- First finger: magnetic field.
- Middle finger: induced current.

The commutator makes the external terminal output unidirectional (with ripple).

## 4. DC motor principle

A current-carrying conductor in a magnetic field experiences force. For a conductor perpendicular to the field:

$$F=BIl$$

where $B$ is flux density (T), $I$ is current (A) and $l$ is active conductor length (m).

Fleming's **left-hand rule** gives force direction:
- Thumb: force/motion.
- First finger: field.
- Middle finger: current.

Forces on armature conductors produce torque.

## 5. Back emf

When the motor rotates, its armature conductors generate an induced emf opposing the applied voltage. This is back emf:

$$V=E_b+I_aR_a$$

$$\boxed{E_b=V-I_aR_a}$$

$V$ is armature supply voltage, $E_b$ back emf, $I_a$ armature current and $R_a$ armature resistance.

## 6. DC machine EMF equation

$$\boxed{E=\frac{P\Phi ZN}{60A}}$$

- $P$: number of poles.
- $\Phi$: flux per pole (Wb).
- $Z$: total armature conductors.
- $N$: speed (rpm).
- $A$: number of parallel paths.

For simplex lap winding, $A=P$; for simplex wave winding, $A=2$.

### Example

A generator has 4 poles, flux 0.02 Wb per pole, 400 conductors, speed 1200 rpm and 4 parallel paths.

$$E=\frac{4(0.02)(400)(1200)}{60(4)}=160\text{ V}$$

## 7. Field excitation types

- **Separately excited:** field winding supplied by a separate source.
- **Self-excited:** field winding supplied by the machine itself.

Self-excited types:
- Shunt: field winding in parallel with armature.
- Series: field winding in series with armature.
- Compound: combines shunt and series field windings.

## 8. Torque relation

Electromagnetic torque is proportional to flux per pole and armature current:

$$T=k\Phi I_a$$

For approximately constant flux, torque is approximately proportional to armature current.

## 9. Generator versus motor

| Generator | Motor |
|---|---|
| Mechanical input | Electrical input |
| Electrical output | Mechanical output |
| Induced generated emf | Back emf opposes supply |
| Electromagnetic torque opposes prime mover | Electromagnetic torque drives rotation |

## 10. Practice and answers

1. State energy conversion in a DC generator and motor. **Answer:** Mechanical-to-electrical; electrical-to-mechanical.
2. What does a commutator do? **Answer:** Provides mechanical rectification in generator operation and maintains suitable current direction in motor armature conductors.
3. Which Fleming rule applies to a motor? **Answer:** Left-hand.
4. Which applies to a generator? **Answer:** Right-hand.
5. A machine has 4 poles, 600 conductors, flux 0.015 Wb, 1000 rpm and 2 parallel paths. Find emf. **Answer:** $E=4(0.015)(600)(1000)/(60(2))=300$ V.
6. State the torque relation. **Answer:** $T=k\Phi I_a$.

**Quick revision:** $E=P\Phi ZN/(60A)$; $E_b=V-I_aR_a$; $T\propto\Phi I_a$.