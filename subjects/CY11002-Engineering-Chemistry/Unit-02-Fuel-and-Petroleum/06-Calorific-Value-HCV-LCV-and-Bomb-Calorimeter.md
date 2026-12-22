# Lesson 06 — Calorific Value, HCV, LCV and Bomb Calorimeter

## 1. Calorific value

The **calorific value** of a fuel is the heat released when a unit quantity of it undergoes complete combustion under specified conditions.

For solid and liquid fuels, use kJ/kg or kcal/kg. For gases, use energy per unit volume, such as kJ/m³, and state the reference temperature and pressure.

Two important values are:

- **Higher calorific value (HCV)**, also called gross calorific value (GCV).
- **Lower calorific value (LCV)**, also called net calorific value (NCV).

## 2. HCV vs LCV

During combustion, hydrogen in the fuel forms water vapour. If the combustion products are cooled enough for this water vapour to condense, its latent heat is recovered.

**HCV:** includes the heat recovered when the product water vapour condenses.

**LCV:** assumes the product water remains as vapour, so its latent heat is not recovered.

Therefore:

$$LCV < HCV$$

For a fuel containing \(H\)% hydrogen by mass, a commonly used engineering approximation is:

$$LCV = HCV - 0.09H\\,L$$

where:
- \(H\) is the numerical percentage of hydrogen (for example, use 6 for 6%),
- \(L\) is the latent heat of vaporisation of water in the same energy-per-mass units as the calorific value.

If \(h\) is instead the hydrogen mass fraction (for example, 0.06), the equivalent expression is:

$$LCV = HCV - 9hL$$

The factor 0.09 appears because 1 kg of fuel containing \(H\)% hydrogen forms approximately \(0.09H\) kg of water from hydrogen combustion. Moisture already present in the fuel may also need to be included in a more complete practical calculation.

## 3. Bomb calorimeter

A **bomb calorimeter** measures the heat released by burning a known mass of fuel in excess oxygen inside a strong sealed vessel (the bomb). The bomb is surrounded by a known quantity of water.

<text></text>
### Main parts

- Steel bomb with a sample cup.
- Oxygen inlet and sealed cover.
- Ignition wire/electrodes.
- Water bucket containing a known mass of water.
- Stirrer and thermometer.
- Insulating outer jacket.

### Principle

The fuel burns at nearly constant volume inside the bomb. The heat released is absorbed by the water and calorimeter. From the corrected temperature rise, the heat released per unit mass of fuel is calculated.

### Procedure (conceptual)

1. Weigh a known mass of fuel and place it in the sample cup.
2. Seal the bomb and charge it with oxygen according to the instrument procedure.
3. Place the bomb in the calorimeter water.
4. Record the initial temperature and ignite the sample electrically.
5. Stir and record the maximum temperature, applying the required cooling and other corrections.
6. Calculate HCV from the heat absorbed and the mass of fuel.

## 4. Calculation formula

Let:
- \(m\) = mass of fuel burned (kg),
- \(W\) = mass of water in the bucket (kg),
- \(w\) = water-equivalent of the calorimeter parts (kg),
- \(\Delta T\) = observed temperature rise (°C),
- \(C_w\) = specific heat capacity of water (kJ kg\(^{-1}\) °C\(^{-1}\)),
- \(q_c\) = total correction for fuse wire, cotton thread and acid formation (kJ).

Then a common calculation form is:

$$HCV=\\frac{(W+w)C_w\\Delta T+q_{cool}-q_c}{m}$$

Here, \(q_{cool}\) is the cooling correction expressed as heat-equivalent energy. If the experiment sheet gives a corrected temperature rise instead, use that corrected rise and do not add the cooling correction a second time.

If the water-equivalent \(W+w\) is already expressed as an energy-equivalent heat capacity, the formula is written without multiplying by \(C_w\). Always check the units in the question.

## 5. Solved numerical example

A bomb calorimeter contains 2.0 kg of water. The calorimeter water-equivalent is 0.5 kg. The corrected temperature rise is 2.5°C. Take \(C_w=4.2\) kJ kg\(^{-1}\) °C\(^{-1}\), total corrections \(q_c=1.0\) kJ, and fuel burned \(m=0.001\) kg. Find HCV.

**Step 1: Heat absorbed**

$$Q=(2.0+0.5)\\times4.2\\times2.5=26.25\\text{ kJ}$$

**Step 2: Subtract the non-fuel corrections**

$$Q_f=26.25-1.0=25.25\\text{ kJ}$$

**Step 3: Divide by fuel mass**

$$HCV=\\frac{25.25}{0.001}=25250\\text{ kJ/kg}$$

**Answer:** \(HCV=25,250\\text{ kJ/kg}\).

## 6. Dulong's formula (estimate from ultimate analysis)

A commonly taught empirical estimate of HCV is:

$$HCV\\;(\\text{kcal/kg})=\\frac{1}{100}[8080C+34500(H-\\frac{O}{8})+2240S]$$

where \(C,H,O,S\) are the numerical mass percentages of carbon, hydrogen, oxygen and sulphur.

This is an approximate correlation, not a substitute for an actual calorimeter measurement. Use the exact version and units specified by your course or question.

### Example

For a fuel with \(C=80\%\), \(H=5\%\), \(O=8\%\), and \(S=2\%\):

$$H-\\frac{O}{8}=5-1=4$$

$$HCV=\\frac{1}{100}[8080(80)+34500(4)+2240(2)]$$

$$=\\frac{1}{100}[646400+138000+4480]$$

$$=7888.8\\text{ kcal/kg}$$

## 7. Exam-ready questions

**Q1. Define HCV and LCV. (2 marks)**  
HCV includes the heat recovered by condensing product water vapour. LCV excludes this latent heat because the water is assumed to leave as vapour.

**Q2. Why is HCV greater than LCV? (2 marks)**  
HCV includes the latent heat released when combustion water vapour condenses, whereas LCV does not recover that heat.

**Q3. State the principle of a bomb calorimeter. (3 marks)**  
A known mass of fuel is burnt in excess oxygen at nearly constant volume. The heat released is absorbed by a known quantity of water and the calorimeter; the corrected temperature rise gives the heat of combustion.

**Q4. Name three corrections used in bomb calorimetry. (2 marks)**  
Cooling correction, fuse-wire correction and acid-formation correction; a thread correction may also be required.

## 8. Practice

1. Which is larger, HCV or LCV?
2. Why is oxygen supplied in a bomb calorimeter?
3. A fuel has HCV 30,000 kJ/kg. If the latent-heat deduction is 2,400 kJ/kg, find LCV.
4. In Dulong's formula, what do C and S represent?

**Answers:** 1. HCV. 2. To ensure complete combustion in excess oxygen. 3. 27,600 kJ/kg. 4. Mass percentages of carbon and sulphur.

## 9. One-minute revision

- HCV includes condensation heat; LCV excludes it.
- Bomb calorimeter: sealed oxygen bomb, known water quantity, corrected temperature rise.
- Heat absorbed = water + calorimeter heat capacity × corrected rise.
- Subtract fuse-wire/thread/acid corrections before dividing by fuel mass.
- Dulong's formula estimates HCV from elemental composition.
