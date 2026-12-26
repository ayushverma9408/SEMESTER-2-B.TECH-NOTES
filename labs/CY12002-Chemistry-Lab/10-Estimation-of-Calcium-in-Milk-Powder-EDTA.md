# Experiment 10 — Estimation of Calcium in Milk Powder using EDTA

> **Protocol note:** This guide describes the analytical principle and calculation framework. Milk powder requires sample preparation (typically dissolution/ashing or another prescribed treatment) before titration. Follow the departmental manual for the exact preparation, reagents, pH, indicator, aliquot, and endpoint. Do not assume that a direct titration of untreated powder is valid.

## 1. Aim

To estimate the calcium content of the supplied milk powder sample by complexometric titration with standard EDTA solution.

## 2. Learning objectives

- Explain EDTA complex formation with calcium ions.
- Understand why milk powder must be prepared into a suitable solution.
- Distinguish calcium-selective conditions from total calcium-plus-magnesium hardness conditions.
- Calculate calcium content as mg per aliquot, mg/L of prepared solution, or mg per 100 g of powder.

## 3. Principle

EDTA (ethylenediaminetetraacetic acid) forms a stable 1:1 complex with calcium ions:

\[
\mathrm{Ca^{2+}+Y^{4-}\rightleftharpoons[CaY]^{2-}}
\]

where \(Y^{4-}\) represents the fully deprotonated EDTA form. The actual EDTA species present depends on pH, which is why the prescribed buffer or pH adjustment is important.

A calcium-selective titration commonly uses a high-pH medium and murexide indicator. Under suitable alkaline conditions, magnesium is suppressed by precipitation as magnesium hydroxide, allowing calcium to be titrated more selectively. The colour transition is method- and indicator-condition-dependent; use the endpoint colour specified by the lab manual.

The calcium measured in the prepared aliquot is related to the calcium originally present in the powder through the sample-preparation volume, aliquot fraction, and any dilution.

## 4. Why sample preparation matters

Milk powder contains proteins, fats, carbohydrates, minerals, and other components. These can make a direct complexometric titration unreliable. A prescribed preparation step is needed to bring calcium into a measurable solution and reduce matrix interference.

The department may prescribe digestion, ashing followed by dissolution, or another validated preparation. The steps are not interchangeable without approval. Record:
- Mass of milk powder taken.
- Preparation method and reagents.
- Final volume of prepared sample solution.
- Any additional dilution.
- Aliquot volume used for titration.

## 5. Reagents and apparatus

Use only the reagents and concentrations specified by the laboratory manual. A typical calcium–EDTA method may use:
- Supplied milk powder sample.
- Standard EDTA solution.
- The prescribed sample-preparation reagents.
- Required alkaline solution or buffer.
- Murexide indicator, if specified.
- Distilled water.
- Analytical balance, beakers, volumetric flask, pipette, burette, conical flask, funnel, wash bottle, and heating/digestion equipment only if prescribed.

## 6. Procedure — method outline

1. Accurately weigh the milk powder sample and record its mass, \(m_s\), in grams.
2. Prepare the sample using the exact digestion/ashing/dissolution method specified in the departmental manual.
3. Quantitatively transfer the prepared solution to a volumetric flask and make up to the prescribed final volume, \(V_f\).
4. If required, make a further recorded dilution. Mix thoroughly.
5. Pipette a known aliquot, \(V_a\), of the prepared solution into a conical flask.
6. Adjust pH and add the specified indicator as directed by the manual.
7. Titrate with standard EDTA to the prescribed endpoint. Repeat to obtain concordant titres.
8. Record actual sample mass, flask volume, aliquot, dilution, EDTA concentration, and titre.

This is an outline only. Do not improvise heating, digestion reagents, or sample-treatment conditions.

## 7. Observation table

### Sample preparation

| Quantity | Recorded value |
|---|---:|
| Mass of milk powder, \(m_s\) | ______ g |
| Final prepared solution volume, \(V_f\) | ______ mL |
| Additional dilution factor, \(D\) | ______ |
| Aliquot titrated, \(V_a\) | ______ mL |

### EDTA titration

| Observation | Reading |
|---|---:|
| Molarity of EDTA, \(M_E\) | ______ mol L⁻¹ |
| Initial burette reading | ______ mL |
| Final burette reading | ______ mL |
| Titre, \(V_E\) | ______ mL |
| Concordant titre / mean titre | ______ mL |
| Indicator and endpoint description | ______ |

## 8. Calculations

Let:
- \(M_E\) = EDTA molarity (mol L⁻¹)
- \(V_E\) = mean EDTA titre (mL)
- \(V_a\) = aliquot volume titrated (mL)
- \(V_f\) = final prepared solution volume (mL)
- \(D\) = additional dilution factor, defined as original prepared-solution concentration divided by diluted-solution concentration
- \(m_s\) = milk powder mass (g)
- Molar mass of calcium = 40.078 g mol⁻¹

Since calcium and EDTA react in a 1:1 mole ratio:

\[
n(Ca^{2+})=M_EV_E/1000
\]

Mass of calcium in the titrated aliquot:

\[
\boxed{m_{Ca,aliquot}(\mathrm{mg})=40.078M_EV_E}
\]

The entire prepared sample contains \(V_f/V_a\) times the calcium in the aliquot. Applying any additional dilution factor:

\[
m_{Ca,total}(\mathrm{mg})=
40.078M_EV_E\times\frac{V_f}{V_a}\times D
\]

Calcium content per 100 g of milk powder:

\[
\boxed{
Ca\;(\mathrm{mg/100\,g})=
\frac{4007.8M_EV_E V_fD}{V_a m_s}
}
\]

Check the definition of \(D\): it must be 1 if no additional dilution occurred. If the dilution has already been incorporated into the recorded final volume, do not apply it a second time.

### Illustrative calculation only

Suppose, solely to demonstrate the calculation, that:
- \(M_E=0.00300\;\mathrm{mol/L}\)
- \(V_E=8.00\;\mathrm{mL}\)
- \(V_a=10.00\;\mathrm{mL}\)
- \(V_f=100.0\;\mathrm{mL}\)
- \(D=1\)
- \(m_s=1.00\;\mathrm{g}\)

Then:

\[
m_{Ca,aliquot}=40.078(0.0100)(8.00)=0.9619\;\mathrm{mg}
\]

\[
Ca=\frac{4007.8(0.0100)(8.00)(100.0)}
{(10.00)(1.00)}
=961.87\;\mathrm{mg/100\,g}
\]

These invented numbers are for arithmetic practice only and are not actual results or a typical product value.

## 9. Result

The calcium content of the supplied milk powder sample is ______ mg per 100 g of powder, calculated from the measured EDTA titre and the recorded sample-preparation and dilution factors.

## 10. Precautions and sources of error

- Use the exact sample preparation prescribed by the instructor; incomplete extraction/dissolution can cause a low result.
- Quantitatively transfer the sample and rinse all vessels as directed.
- Record the sample mass and all volumetric dilution steps carefully.
- Do not double-count dilution factors.
- Use the specified pH and indicator conditions; pH affects EDTA complex formation and indicator behaviour.
- A method intended for total hardness can measure calcium plus magnesium; do not report it as calcium alone without the prescribed selectivity step.
- Add EDTA slowly near the endpoint and swirl consistently.
- Use concordant titres and actual observations.
- Wear appropriate PPE and follow the lab's instructions for heating, digestion reagents, and waste disposal.

## 11. Troubleshooting

| Problem | Possible reason | What to check |
|---|---|---|
| Titre is unexpectedly low | Incomplete sample dissolution or transfer | Review the prescribed preparation and quantitative transfer |
| Titre is unexpectedly high | Other metal ions also consume EDTA | Check masking/separation and selectivity instructions |
| Endpoint is indistinct | Incorrect pH, indicator condition, or matrix interference | Confirm the manual's buffer and indicator instructions |
| Replicates disagree | Inconsistent sample preparation or endpoint judgement | Mix the prepared sample thoroughly and repeat consistently |
| Calculated powder content is implausible | Incorrect flask/aliquot/dilution factor | Recheck every volume and the definition of D |

## 12. Viva questions

1. **What is the principle of EDTA titration?**  
   Formation of a stable metal–EDTA complex, generally in a 1:1 mole ratio.

2. **What is the mole ratio of calcium to EDTA?**  
   1:1.

3. **Why must milk powder be prepared before titration?**  
   Its complex matrix must be treated so calcium becomes measurable in solution and interfering components are controlled.

4. **What does EDTA stand for?**  
   Ethylenediaminetetraacetic acid.

5. **What is a complexometric titration?**  
   A titration based on formation of a coordination complex between a metal ion and a ligand.

6. **Why is pH controlled?**  
   EDTA protonation and complex stability, as well as indicator colour, depend on pH.

7. **Which indicator is commonly used for calcium at high pH?**  
   Murexide, when specified by the method.

8. **Why may high pH help distinguish calcium from magnesium?**  
   Magnesium can precipitate as magnesium hydroxide under suitable alkaline conditions.

9. **Why should a total-hardness titration not automatically be called a calcium titration?**  
   Total hardness can include both calcium and magnesium.

10. **What is quantitative transfer?**  
    Transferring the entire sample portion, including rinsings, so no analyte is lost.

11. **What happens if the aliquot volume is recorded incorrectly?**  
    The scaling from aliquot to the full prepared sample will be wrong.

12. **Why is a dilution factor used?**  
    To account for any extra dilution between preparation of the stock sample solution and titration.

13. **What does a concordant titre indicate?**  
    Repeated titrations have sufficiently close values under the lab's acceptance criterion.

14. **Why must the method's sample preparation be followed exactly?**  
    Different digestion and dissolution methods can affect analyte recovery and interference.

## 13. Understanding check

1. Write the calcium–EDTA complexation equation.
2. Explain why calcium and EDTA have a 1:1 mole ratio.
3. A prepared solution is made to 100 mL and a 10 mL aliquot is titrated. What factor scales aliquot calcium to the full flask?
4. Explain the difference between sample preparation volume and aliquot volume.
5. Describe how magnesium can interfere with a non-selective EDTA titration.
6. Identify where the additional dilution factor belongs in the final calculation.

## 14. Lab-record checklist

- [ ] Aim and principle written.
- [ ] Sample preparation method copied from the lab manual.
- [ ] Sample mass and final flask volume recorded.
- [ ] Aliquot and any additional dilution recorded.
- [ ] EDTA concentration and indicator/pH conditions recorded.
- [ ] Actual concordant titres entered.
- [ ] 1:1 stoichiometry and calculation shown.
- [ ] Dilution factor applied exactly once.
- [ ] Result expressed in mg/100 g of powder.
- [ ] Precautions and relevant safety instructions included.

---
*Prepared as a learning guide for CY12002. The instructor's laboratory manual and safety instructions take precedence over this general method outline.*
