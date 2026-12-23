# Lesson 01 — Electrical Safety and Basic Electrical Quantities

> **Unit I · Electrical Safety and DC Networks**

## 1. Why electrical safety comes first

Electrical circuits are useful because they transfer and control energy. The same energy can cause electric shock, burns, fire or equipment damage if a circuit is faulty or handled carelessly.

This lesson introduces the basic safety ideas and the quantities used throughout circuit analysis. It is a conceptual study note—not a guide to working on live electrical equipment.

## 2. Essential electrical safety principles

- Never touch exposed conductors or damaged electrical equipment.
- Never assume a circuit is safe merely because a switch is off. Isolation and verification must be performed by a qualified person using appropriate procedures and equipment.
- Keep electrical equipment away from water and damp conditions unless it is specifically designed and rated for that environment.
- Do not overload sockets, extension boards or power strips.
- Use correctly rated protective devices and properly maintained equipment.
- Protective earthing provides a low-impedance path for fault current so that protective devices can operate. It is not a substitute for safe isolation.
- A fuse or circuit breaker protects a circuit against specified overcurrent conditions; it does not make every form of electric contact safe.
- In a laboratory, follow the instructor's procedure, warning labels and institutional safety rules. Do not modify or energise a circuit without authorisation.

### Important terms

| Term | Meaning |
|---|---|
| Electric shock | Physiological effect caused by electric current passing through the body |
| Insulation | Material or arrangement that restricts unwanted current flow |
| Earthing / grounding | Connection to the earth reference or protective earth, according to the system |
| Fuse | Protective device that interrupts a circuit when its element melts under specified overcurrent |
| Circuit breaker | Resettable switching device that interrupts a circuit under specified fault conditions |
| Overload | Current above the intended operating value in an otherwise connected circuit |
| Short circuit | An unintended low-impedance connection between points at different potentials |

## 3. The four basic circuit quantities

### 3.1 Electric charge, Q

Electric charge is a property of matter measured in coulombs (C).

The magnitude of charge transferred by a constant current is

$$Q=It$$

where:
- $Q$ = charge in coulombs (C);
- $I$ = current in amperes (A);
- $t$ = time in seconds (s).

For time-varying current,

$$Q=\int_{t_1}^{t_2}i(t)\,dt.$$

### 3.2 Electric current, I

Current is the rate at which electric charge crosses a chosen surface.

$$i(t)=\frac{dQ}{dt}.$$

For constant current,

$$I=\frac{Q}{t}.$$

One ampere means one coulomb of charge transferred per second:

$$1\text{ A}=1\text{ C/s}.$$

**Conventional current direction** is defined as the direction positive charge would move. In metallic conductors, electrons drift in the opposite direction.

### 3.3 Voltage or potential difference, V

Voltage between two points is the change in electric potential energy per unit charge.

$$V_{AB}=\frac{W_{A\to B}}{Q}$$

where $W_{A\to B}$ is the energy transferred per charge, with the sign depending on the chosen direction and convention.

The unit is the volt (V):

$$1\text{ V}=1\text{ J/C}.$$

Voltage is always a difference between two points. Saying that a point has a voltage is incomplete unless a reference point is understood.

### 3.4 Power, P

Power is the rate of transfer or conversion of energy.

$$p(t)=\frac{dw}{dt}.$$

For a circuit element using the passive sign convention,

$$p(t)=v(t)i(t).$$

For constant DC values,

$$P=VI.$$

The unit is the watt (W):

$$1\text{ W}=1\text{ J/s}.$$

If $P$ is constant over time $t$, the energy transferred is

$$E=Pt.$$

## 4. Resistance and Ohm's law

Resistance describes how strongly an element opposes current under specified conditions.

$$R=\frac{V}{I}$$

For an ohmic resistor under constant physical conditions,

$$V=IR.$$

where:
- $V$ = voltage across the resistor (V);
- $I$ = current through it (A);
- $R$ = resistance (ohm, $\Omega$).

The equivalent power expressions for an ohmic resistor are

$$P=VI=I^2R=\frac{V^2}{R}.$$

These expressions are equivalent when Ohm's law applies to the element.

### Conductance

Conductance is the reciprocal of resistance:

$$G=\frac{1}{R}.$$

Its unit is the siemens (S). Thus,

$$I=GV.$$

## 5. Worked examples

### Example 1 — Charge transferred

A constant current of 2.5 A flows for 4 minutes. Find the charge transferred.

**Step 1: Convert time to seconds.**

$$t=4(60)=240\text{ s}.$$

**Step 2: Apply the charge equation.**

$$Q=It=2.5(240).$$

$$\boxed{Q=600\text{ C}.}$$

### Example 2 — Current from transferred charge

A charge of 900 C passes a point in 3 minutes. Find the average current.

$$t=3(60)=180\text{ s}.$$

$$I=\frac{Q}{t}=\frac{900}{180}.$$

$$\boxed{I=5\text{ A}.}$$

### Example 3 — Resistor current and power

A 12 $\Omega$ resistor has 24 V across it. Find its current and power.

Using Ohm's law,

$$I=\frac{V}{R}=\frac{24}{12}=2\text{ A}.$$

Power is

$$P=VI=24(2).$$

$$\boxed{P=48\text{ W}.}$$

Check using the alternative expression:

$$P=I^2R=2^2(12)=48\text{ W}.$$

Both methods agree.

### Example 4 — Energy consumed

A device operates at a constant power of 60 W for 5 minutes. Find the energy transferred in joules.

$$t=5(60)=300\text{ s}.$$

$$E=Pt=60(300).$$

$$\boxed{E=18\,000\text{ J}=18\text{ kJ}.}$$

## 6. Sign convention: passive sign convention

For a circuit element, use the passive sign convention when the reference current enters the terminal marked positive for voltage.

Then

$$p=vi.$$

- If $p>0$, the element absorbs power under this convention.
- If $p<0$, the element delivers power to the rest of the circuit.

A negative power value is not automatically an error. It may simply mean that the element is supplying energy.

## 7. Common unit conversions

| Quantity | Conversion |
|---|---|
| Time | $1\text{ min}=60\text{ s}$ |
| Charge | $1\text{ Ah}=3600\text{ C}$ |
| Power | $1\text{ kW}=1000\text{ W}$ |
| Energy | $1\text{ kWh}=3.6\times10^6\text{ J}$ |
| Resistance | $1\text{ k}\Omega=1000\Omega$ |
| Current | $1\text{ mA}=10^{-3}\text{ A}$ |

**Do not confuse kW and kWh:** kilowatt is a unit of power; kilowatt-hour is a unit of energy.

## 8. Practice questions

Try these before checking the answers.

1. A current of 0.8 A flows for 150 s. Find the charge transferred.
2. A charge of 2.4 kC passes a point in 8 minutes. Find the average current.
3. A 30 $\Omega$ resistor is connected across 15 V. Find its current and power.
4. A 100 W lamp operates for 2.5 hours. Find the energy consumed in kWh and joules.
5. An element has $v=10$ V with the reference current entering its positive terminal at $i=-0.4$ A. Find its power and state whether it absorbs or delivers power.

### Answers

1. $Q=0.8(150)=\boxed{120\text{ C}}$.
2. $I=2400/480=\boxed{5\text{ A}}$.
3. $I=15/30=\boxed{0.5\text{ A}}$; $P=VI=\boxed{7.5\text{ W}}$.
4. $E=0.1(2.5)=\boxed{0.25\text{ kWh}}=\boxed{900\,000\text{ J}}$.
5. $p=vi=10(-0.4)=\boxed{-4\text{ W}}$; the element delivers 4 W under the stated reference convention.

## 9. Quick revision sheet

| Quantity | Definition / relation | SI unit |
|---|---|---|
| Charge | $Q=\int i\,dt$ | C |
| Current | $i=dQ/dt$ | A |
| Voltage | $V=W/Q$ | V |
| Resistance | $R=V/I$ for an ohmic element | $\Omega$ |
| Conductance | $G=1/R$ | S |
| Power | $p=vi$ | W |
| Energy | $E=\int p\,dt$ | J |

## 10. What comes next?

The next lesson develops the two foundational network laws:

- **Kirchhoff's Current Law (KCL):** conservation of charge at a node.
- **Kirchhoff's Voltage Law (KVL):** conservation of energy around a closed loop.

These laws are the starting point for solving multi-element DC networks.
