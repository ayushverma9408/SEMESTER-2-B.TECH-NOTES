# Lesson 14 — Galvanic Cells, Cell EMF and the Nernst Equation

## 1. What is a galvanic cell?

A **galvanic cell** converts the chemical energy of a spontaneous redox reaction into electrical energy.

A common example is the Daniell cell, made from zinc and copper half-cells.

## 2. Daniell cell

The cell contains:
- a zinc electrode dipped in a zinc-ion solution,
- a copper electrode dipped in a copper-ion solution,
- an external wire connecting the electrodes,
- a salt bridge connecting the two solutions.

The half-reactions are:

**At the anode (oxidation):**

$$Zn(s)\\rightarrow Zn^{2+}(aq)+2e^-$$

**At the cathode (reduction):**

$$Cu^{2+}(aq)+2e^-\\rightarrow Cu(s)$$

**Overall reaction:**

$$Zn(s)+Cu^{2+}(aq)\\rightarrow Zn^{2+}(aq)+Cu(s)$$

Electrons travel through the external wire from zinc to copper.

## 3. Role of the salt bridge

A salt bridge contains an electrolyte whose ions can migrate between the half-cells.

Its functions:
1. Completes the internal ionic circuit.
2. Maintains electrical neutrality by allowing ions to migrate.
3. Minimises direct mixing of the two electrolytes.
4. Helps prevent charge build-up that would stop current flow.

The salt bridge does not carry electrons through the solution; ions carry charge inside the cell.

## 4. Cell notation

The Daniell cell is written:

$$Zn(s)|Zn^{2+}(aq)||Cu^{2+}(aq)|Cu(s)$$

Conventions:
- A single vertical line represents a phase boundary.
- A double vertical line represents the salt bridge or liquid junction.
- The anode is written on the left and the cathode on the right for the usual galvanic-cell notation.

## 5. Cell EMF

The **electromotive force (EMF)** is the potential difference between the two electrodes when no current is drawn (open-circuit condition).

For a cell using standard reduction potentials:

$$E^\\circ_{cell}=E^\\circ_{cathode}-E^\\circ_{anode}$$

Here both tabulated values are written as reduction potentials.

For the Daniell cell:

$$E^\\circ_{cell}=0.34-(-0.76)=1.10\\text{ V}$$

A positive standard cell potential indicates that the cell reaction as written is spontaneous under standard conditions.

## 6. Relationship between cell potential and Gibbs energy

The maximum electrical work obtainable from a reversible cell is related to Gibbs free-energy change:

$$\\Delta G=-nFE_{cell}$$

Under standard conditions:

$$\\Delta G^\\circ=-nFE^\\circ_{cell}$$

where:
- \(n\) = number of moles of electrons transferred per balanced reaction,
- \(F\) = Faraday constant, approximately \(96485\\text{ C mol}^{-1}\),
- \(E_{cell}\) = cell potential in volts.

A positive cell potential corresponds to a negative Gibbs free-energy change for the cell reaction as written.

## 7. Nernst equation

Electrode potential depends on concentration (more precisely, activity) as well as temperature.

For a general cell reaction:

$$aA+bB\\rightarrow cC+dD$$

the reaction quotient is:

$$Q=\\frac{a_C^c a_D^d}{a_A^a a_B^b}$$

Activities of pure solids and pure liquids are taken as 1.

The Nernst equation is:

$$E=E^\\circ-\\frac{RT}{nF}\\ln Q$$

At 298 K, using base-10 logarithms:

$$E=E^\\circ-\\frac{0.0591}{n}\\log_{10}Q$$

For a cell, use the overall balanced cell reaction to calculate \(Q\).

## 8. Solved numerical — cell EMF

For the Daniell cell at 298 K, suppose:

- \(E^\\circ_{cell}=1.10\\) V,
- \([Zn^{2+}]=0.10\\) M,
- \([Cu^{2+}]=1.0\\) M.

The overall reaction transfers \(n=2\) electrons.

Reaction quotient:

$$Q=\\frac{[Zn^{2+}]}{[Cu^{2+}]}=\\frac{0.10}{1.0}=0.10$$

Nernst equation:

$$E=1.10-\\frac{0.0591}{2}\\log_{10}(0.10)$$

Since \(\log_{10}(0.10)=-1\):

$$E=1.10+0.02955=1.12955\\text{ V}$$

**Answer:** \(E\\approx1.130\\) V.

## 9. Solved numerical — Gibbs energy

For the standard Daniell cell, \(n=2\) and \(E^\\circ=1.10\\) V.

$$\\Delta G^\\circ=-2\\times96485\\times1.10$$

$$\\Delta G^\\circ=-212267\\text{ J mol}^{-1}\\approx-212.3\\text{ kJ mol}^{-1}$$

The negative value indicates spontaneity in the direction written under standard conditions.

## 10. Exam-ready questions

**Q1. What is the function of a salt bridge? (3 marks)**  
It completes the ionic circuit, maintains electrical neutrality and limits direct mixing of electrolytes.

**Q2. Write the cell notation of a Daniell cell. (2 marks)**  
\(Zn|Zn^{2+}||Cu^{2+}|Cu\).

**Q3. Calculate the standard EMF if cathode and anode reduction potentials are +0.80 V and −0.40 V. (2 marks)**  
\(E^\\circ_{cell}=0.80-(-0.40)=1.20\\) V.

**Q4. State the Nernst equation at 298 K. (2 marks)**  
\(E=E^\\circ-(0.0591/n)\\log_{10}Q\).

## 11. Practice

1. In a Daniell cell, which electrode loses mass?
2. In which direction do electrons flow through the wire?
3. What is the value of Faraday's constant approximately?
4. If \(Q=1\), what is \(E\) at a fixed temperature?
5. For a spontaneous cell reaction, what is the sign of \(\Delta G\)?

**Answers:** 1. Zinc anode. 2. Zinc to copper. 3. \(96485\\text{ C mol}^{-1}\). 4. \(E=E^\\circ\). 5. Negative.

## 12. One-minute revision

- Daniell cell: Zn anode, Cu cathode.
- Salt bridge: ionic circuit and charge balance.
- \(E^\\circ_{cell}=E^\\circ_{cathode}-E^\\circ_{anode}\), using reduction potentials.
- \(\Delta G=-nFE\).
- Nernst: \(E=E^\\circ-(RT/nF)\\ln Q\).
- At 298 K: \(E=E^\\circ-(0.0591/n)\\log_{10}Q\).
