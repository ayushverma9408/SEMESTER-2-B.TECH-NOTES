# Lesson 18 — Three-Phase Induction Motor

## 1. Definition

A three-phase induction motor converts three-phase AC electrical energy into mechanical rotational energy. Rotor current is induced by the rotating magnetic field produced by the stator.

It is widely used because of its robust construction and reliable operation.

## 2. Main parts

**Stator:** stationary laminated core with three-phase windings. Balanced three-phase currents produce a rotating magnetic field.

**Rotor:** rotating part separated from stator by a small air gap.

Two common rotor types:
- **Squirrel-cage:** conducting bars connected by end rings; simple and robust.
- **Wound/slip-ring:** three-phase rotor winding connected to slip rings; external resistance can be introduced in suitable designs.

## 3. Rotating magnetic field and synchronous speed

Three-phase stator currents separated by $120^\circ$ produce a rotating magnetic field.

Its speed is:

$$\boxed{N_s=\frac{120f}{P}}$$

where $N_s$ is synchronous speed in rpm, $f$ is supply frequency in Hz and $P$ is number of poles.

### Example 1

A four-pole motor operates at 50 Hz:

$$N_s=\frac{120(50)}{4}=1500\text{ rpm}$$

## 4. Why rotor speed is below synchronous speed

The rotating field cuts rotor conductors, inducing rotor emf and current. Their interaction produces torque.

If the rotor reached synchronous speed, there would be no relative motion between the field and rotor conductors. In the ideal induction-motor model, rotor emf/current and torque would then vanish. Thus, during motoring, rotor speed remains below synchronous speed.

## 5. Slip

Slip is the relative difference between synchronous speed and rotor speed:

$$\boxed{s=\frac{N_s-N_r}{N_s}}$$

Percentage slip:

$$\boxed{\%s=\frac{N_s-N_r}{N_s}\times100}$$

$N_r$ is rotor speed in rpm. At standstill, $s=1$ (100%); in normal motoring operation, $0<s<1$.

### Example 2

A four-pole, 50 Hz motor runs at 1440 rpm.

$$N_s=1500\text{ rpm}$$

$$s=\frac{1500-1440}{1500}=0.04=4\%$$

## 6. Rotor frequency

Rotor current frequency is:

$$\boxed{f_r=sf}$$

At standstill, $s=1$ and rotor frequency equals supply frequency. At normal speed, rotor frequency is lower.

### Example 3

Slip is 3% and supply frequency is 50 Hz.

$$f_r=0.03(50)=1.5\text{ Hz}$$

## 7. Direction of rotation

The rotating field direction depends on phase sequence. Interchanging any two supply phases reverses phase sequence and therefore reverses the rotating field direction. Any actual wiring changes must be performed by qualified personnel with properly isolated equipment.

## 8. Advantages and applications

Advantages: robust, simple construction (especially squirrel-cage type), reliable operation.

Applications: pumps, fans, conveyors, compressors, machine tools and industrial drives.

## 9. Practice and answers

1. A six-pole motor operates at 50 Hz. Find synchronous speed. **Answer:** $120(50)/6=1000$ rpm.
2. $N_s=1000$ rpm and $N_r=960$ rpm. Find slip. **Answer:** 4%.
3. Slip is 5% on a 50 Hz supply. Find rotor frequency. **Answer:** 2.5 Hz.
4. Why does an induction motor not produce torque at synchronous speed in the ideal model? **Answer:** No relative motion, so no induced rotor emf/current.
5. What produces the rotating field? **Answer:** Balanced three-phase stator currents.
6. Distinguish squirrel-cage and wound rotor. **Answer:** Bars/end rings versus a wound rotor connected through slip rings.

**Quick revision:** $N_s=120f/P$; $s=(N_s-N_r)/N_s$; $f_r=sf$.