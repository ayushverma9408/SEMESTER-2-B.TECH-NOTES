# Lesson 104 — BJT and MOSFET Biasing and Switching Case Studies

## 1. BJT DC operating point

For a voltage-divider bias network, replace the base-side divider by its Thevenin equivalent:

\[
V_{th}=V_{CC}\frac{R_2}{R_1+R_2},\qquad
R_{th}=R_1\parallel R_2
\]

For an emitter-grounded circuit in the forward-active approximation:

\[
I_B=\frac{V_{th}-V_{BE}}{R_{th}},\qquad
I_C=\beta I_B
\]

Then check:

\[
V_{CE}=V_{CC}-I_CR_C
\]

The active-region assumption must be checked. If the calculated collector current would require an impossible voltage drop, the transistor is driven into saturation and the active-region equation is no longer valid.

## 2. Worked case: check the active region

Given \(V_{CC}=12\text{ V}\), \(R_C=2\text{ k}\Omega\), \(V_{th}=1.2\text{ V}\), \(R_{th}=20\text{ k}\Omega\), \(V_{BE}=0.7\text{ V}\) and \(\beta=100\):

\[
I_B=\frac{1.2-0.7}{20\,000}=25\,\mu\text{A}
\]

\[
I_C=100(25\,\mu\text{A})=2.5\text{ mA}
\]

\[
V_{CE}=12-(2.5\text{ mA})(2\text{ k}\Omega)=7\text{ V}
\]

The result leaves a substantial collector-emitter voltage, so the active-region assumption is consistent in this simplified model.

## 3. BJT as a switch

- **Cutoff:** base drive is insufficient; collector current is approximately zero in the ideal switch model.
- **Saturation:** sufficient base drive is provided; the transistor behaves approximately like a closed switch with a small \(V_{CE(sat)}\).

Do not use \(I_C=\beta I_B\) as an unlimited current guarantee in saturation. The collector circuit and device ratings set the actual current.

## 4. MOSFET region checks

For a long-channel enhancement NMOS model:

- Cutoff: \(V_{GS}\leq V_{TH}\).
- Triode/linear: \(V_{GS}>V_{TH}\) and \(V_{DS}<V_{GS}-V_{TH}\).
- Saturation: \(V_{GS}>V_{TH}\) and \(V_{DS}\geq V_{GS}-V_{TH}\).

In the ideal square-law model, saturation current is:

\[
I_D=\frac12k_n(V_{GS}-V_{TH})^2
\]

Here \(k_n\) is the process/device parameter as defined by the course convention. Some textbooks absorb the factor \(1/2\) into the parameter; always follow the definition given in the question.

## 5. Common errors

1. Calculating \(I_C=\beta I_B\) and forgetting to check \(V_{CE}\).
2. Confusing \(V_{GS}\) with \(V_{DS}\).
3. Checking MOSFET region using \(V_{DS}\) alone.
4. Mixing square-law parameter conventions.
5. Assuming real transistor parameters are perfectly constant with temperature.

## 6. Practice

An NMOS has \(V_{TH}=2\text{ V}\), \(V_{GS}=5\text{ V}\), and \(V_{DS}=1\text{ V}\). Identify its region using the long-channel model.

\[
V_{GS}-V_{TH}=5-2=3\text{ V}
\]

Since \(V_{GS}>V_{TH}\) and \(V_{DS}=1<3\text{ V}\), the device is in the **triode region**.

**Safety note:** Treat switching circuits as theoretical or simulated examples; real power switching requires correct device ratings, protection and supervised design.

**Exam takeaway:** For BJTs, calculate and verify the operating point. For MOSFETs, compare \(V_{DS}\) with the overdrive voltage \(V_{GS}-V_{TH}\).