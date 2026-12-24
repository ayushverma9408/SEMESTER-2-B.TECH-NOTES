# Lesson 25 — BJT Structure, Operation and Configurations

## 1. What is a BJT?

A bipolar junction transistor (BJT) is a three-terminal semiconductor device used for amplification and switching. It is called bipolar because both electrons and holes participate in its operation.

Its terminals are:
- **Emitter (E):** supplies majority carriers.
- **Base (B):** thin control region.
- **Collector (C):** collects carriers.

Two types are NPN and PNP.

## 2. Structure

An NPN transistor has a thin P-type base between two N-type regions. A PNP transistor has a thin N-type base between two P-type regions.

The emitter is heavily doped, the base is very thin and lightly doped, and the collector is designed to collect carriers and dissipate heat.

## 3. Currents

For either transistor, using conventional current magnitudes:

$$\boxed{I_E=I_C+I_B}$$

- $I_E$: emitter current.
- $I_C$: collector current.
- $I_B$: base current.

The common-emitter current gain is:

$$\boxed{\beta=\frac{I_C}{I_B}}$$

The common-base current gain is:

$$\boxed{\alpha=\frac{I_C}{I_E}}$$

Their relationship is:

$$\boxed{\beta=\frac{\alpha}{1-\alpha}},\qquad
\boxed{\alpha=\frac{\beta}{1+\beta}}$$

### Example

If $I_B=40\ \mu$A and $\beta=100$:

$$I_C=\beta I_B=100(40\ \mu\text{A})=4\text{ mA}$$

$$I_E=I_C+I_B=4.04\text{ mA}$$

## 4. Operating regions (NPN, common-emitter description)

### Cutoff

Both base-emitter and base-collector junctions are reverse biased in the simplified model. Collector current is approximately zero (apart from leakage). The transistor acts like an OFF switch.

### Active region

Base-emitter junction is forward biased and base-collector junction is reverse biased. Collector current is controlled approximately by base current:

$$I_C\approx\beta I_B$$

This region is used for linear amplification.

### Saturation

Both junctions are forward biased. The transistor is fully ON as a switch, and collector current is limited mainly by the external circuit. A small $V_{CE(sat)}$ is often assumed in simple calculations; its actual value depends on the device and current.

## 5. Common transistor configurations

| Configuration | Common terminal | Typical feature |
|---|---|---|
| Common base (CB) | Base | Low input resistance; current gain below 1 |
| Common emitter (CE) | Emitter | Useful voltage/current gain; 180° voltage phase inversion in active operation |
| Common collector (CC) | Collector | Voltage gain near 1; high input resistance; often called emitter follower |

## 6. NPN and PNP

NPN and PNP devices have opposite polarities for the same operating role. The arrow on the emitter symbol indicates conventional emitter-current direction: out for NPN, in for PNP.

Do not assume that terminal voltages have identical signs for NPN and PNP; state the transistor type and voltage reference before calculating.

## 7. BJT as amplifier and switch

- **Amplifier:** bias the transistor in the active region and apply a small signal around the operating point.
- **Switch:** use cutoff for OFF and saturation for ON.

A transistor intended as a switch should not be analyzed using the active-region gain equation once it is saturated.

## 8. Practice questions

1. Name the three BJT terminals. **Answer:** Emitter, base and collector.
2. Write the current relation. **Answer:** $I_E=I_C+I_B$.
3. If $I_B=20\ \mu$A and $\beta=80$, find $I_C$. **Answer:** 1.6 mA.
4. Which region is used for amplification? **Answer:** Active.
5. Which regions represent OFF and ON switching states? **Answer:** Cutoff and saturation.
6. Which configuration is commonly used for voltage amplification? **Answer:** Common emitter.
7. What is the purpose of a thin, lightly doped base? **Answer:** It allows most carriers injected from the emitter to pass through to the collector with limited recombination.

**Quick revision:** $I_E=I_C+I_B$; $\beta=I_C/I_B$; active = amplifier; cutoff/saturation = switch states.