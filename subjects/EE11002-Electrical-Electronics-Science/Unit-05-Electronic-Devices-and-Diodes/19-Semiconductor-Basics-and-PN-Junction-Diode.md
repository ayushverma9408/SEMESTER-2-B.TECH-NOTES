# Lesson 19 — Semiconductor Basics and PN Junction Diode

## 1. Conductors, insulators and semiconductors

Materials are classified by how easily they allow electric current to flow.

- **Conductors:** many mobile charge carriers; low resistivity (e.g. copper).
- **Insulators:** very few mobile charge carriers; high resistivity (e.g. glass).
- **Semiconductors:** conductivity between conductors and insulators; conductivity can be controlled (e.g. silicon and germanium).

A semiconductor's conductivity generally increases with temperature, unlike the usual behaviour of metallic conductors.

## 2. Energy bands (basic idea)

- **Valence band:** energy band associated with valence electrons.
- **Conduction band:** energy band in which electrons can move through the material and contribute to conduction.
- **Forbidden energy gap:** energy interval between these bands where no allowed electron states occur in the ideal band model.

Semiconductors have a relatively small band gap. Silicon has a larger band gap than germanium.

## 3. Intrinsic and extrinsic semiconductors

An **intrinsic semiconductor** is pure semiconductor material. Thermal energy can create electron-hole pairs.

- Electron: negatively charged mobile carrier.
- Hole: effective positive mobile carrier left by a missing valence electron.

An **extrinsic semiconductor** is doped with a small, controlled amount of impurity to increase conductivity.

### N-type

Doping silicon or germanium with a pentavalent donor (such as phosphorus) contributes an extra electron. Electrons are majority carriers; holes are minority carriers.

### P-type

Doping with a trivalent acceptor (such as boron) creates holes. Holes are majority carriers; electrons are minority carriers.

**Important:** N-type material is electrically neutral overall; P-type material is also electrically neutral overall. The names describe majority carriers, not the net charge of the material.

## 4. PN junction formation

When P-type and N-type regions are joined, electrons diffuse from the N side towards the P side and holes diffuse in the opposite direction. Recombination near the junction leaves fixed ionized atoms, forming a **depletion region**.

The depletion region contains very few mobile carriers and an internal electric field. This creates a potential barrier that opposes further diffusion.

## 5. Forward bias

Connect P side to the positive terminal and N side to the negative terminal.

- External voltage opposes the built-in barrier.
- Depletion region becomes narrower.
- Current increases significantly after the knee region.

For a simple silicon diode model, the forward drop is often approximated as about 0.7 V; for germanium, about 0.3 V. These are approximations, not universal fixed values.

## 6. Reverse bias

Connect P side to the negative terminal and N side to the positive terminal.

- External voltage reinforces the barrier.
- Depletion region becomes wider.
- Only a small reverse leakage current flows before breakdown.

Do not deliberately test breakdown on an unprotected diode.

## 7. Diode symbol and current direction

A diode is a two-terminal device: **anode (A)** and **cathode (K)**. Conventional forward current flows from anode to cathode when forward biased.

## 8. Quick comparison

| Feature | Forward bias | Reverse bias |
|---|---|---|
| P terminal | Positive | Negative |
| N terminal | Negative | Positive |
| Depletion width | Decreases | Increases |
| Current | Large after turn-on region | Small leakage before breakdown |

## 9. Practice questions

1. What are majority carriers in N-type material? **Answer:** Electrons.
2. What are majority carriers in P-type material? **Answer:** Holes.
3. What is the depletion region? **Answer:** The region near a PN junction depleted of mobile carriers, containing fixed ions.
4. Which bias narrows the depletion region? **Answer:** Forward bias.
5. Is N-type semiconductor negatively charged overall? **Answer:** No; it is electrically neutral overall.
6. What is the approximate silicon diode forward drop in the simple constant-voltage model? **Answer:** 0.7 V.

**Quick revision:** N-type → electrons majority; P-type → holes majority; forward bias → barrier decreases; reverse bias → barrier increases.