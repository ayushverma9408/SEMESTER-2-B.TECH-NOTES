# Lesson 30 — Spectroscopy: Solved Numericals and Worked Examples

This lesson practises the main calculations used in introductory spectroscopy. Every solution shows the formula, substitution, units and final result.

## Problem 1 — Calculate frequency from wavelength

**Question:** Find the frequency of radiation having wavelength $600\\,nm$.

**Given:**
- $\\lambda=600\\,nm=600\\times10^{-9}\\,m=6.00\\times10^{-7}\\,m$.
- $c=3.00\\times10^8\\,m\\,s^{-1}$.

**Formula:**

$$c=\\nu\\lambda\\quad\\Rightarrow\\quad\\nu=\\frac{c}{\\lambda}$$

**Substitution:**

$$\\nu=\\frac{3.00\\times10^8}{6.00\\times10^{-7}}$$

$$\\boxed{\\nu=5.00\\times10^{14}\\,Hz}$$

**Meaning:** The radiation completes $5.00\\times10^{14}$ cycles every second.

## Problem 2 — Calculate photon energy

**Question:** Calculate the energy of one photon of the $600\\,nm$ radiation used above.

**Formula:**

$$E=h\\nu$$

Using $h=6.626\\times10^{-34}\\,J\\,s$ and $\\nu=5.00\\times10^{14}\\,s^{-1}$:

$$E=(6.626\\times10^{-34})(5.00\\times10^{14})$$

$$\\boxed{E=3.313\\times10^{-19}\\,J\\ per\\ photon}$$

The energy per mole of such photons is:

$$E_{mol}=E\\times N_A$$

$$=(3.313\\times10^{-19})(6.022\\times10^{23})$$

$$\\boxed{E_{mol}\\approx199.5\\,kJ\\,mol^{-1}}$$

## Problem 3 — Convert wavelength into wavenumber

**Question:** Find the wavenumber corresponding to a wavelength of $5.00\\,\\mu m$.

First convert micrometres into centimetres:

$$5.00\\,\\mu m=5.00\\times10^{-4}\\,cm$$

Use:

$$\\widetilde{\\nu}=\\frac{1}{\\lambda}$$

$$\\widetilde{\\nu}=\\frac{1}{5.00\\times10^{-4}}$$

$$\\boxed{\\widetilde{\\nu}=2000\\,cm^{-1}}$$

**Important:** Wavenumber calculations in IR commonly use wavelength in centimetres.

## Problem 4 — Beer–Lambert law: calculate absorbance

**Question:** A solution has molar absorptivity $\\varepsilon=150\\,L\\,mol^{-1}\\,cm^{-1}$, concentration $c=0.020\\,mol\\,L^{-1}$ and path length $l=1.0\\,cm$. Find absorbance.

**Formula:**

$$A=\\varepsilon lc$$

**Substitution:**

$$A=150\\times1.0\\times0.020$$

$$\\boxed{A=3.0}$$

Absorbance is dimensionless.

## Problem 5 — Find concentration from absorbance

**Question:** A sample has absorbance $0.60$. Its molar absorptivity is $120\\,L\\,mol^{-1}\\,cm^{-1}$ and path length is $1.0\\,cm$. Calculate concentration.

Rearrange Beer–Lambert law:

$$c=\\frac{A}{\\varepsilon l}$$

$$c=\\frac{0.60}{120\\times1.0}$$

$$\\boxed{c=0.0050\\,mol\\,L^{-1}}$$

## Problem 6 — Calculate absorbance from percentage transmittance

**Question:** The percentage transmittance is $25\\%$. Calculate absorbance.

Convert percentage transmittance into a fraction:

$$T=\\frac{25}{100}=0.25$$

Use:

$$A=-\\log_{10}T$$

$$A=-\\log_{10}(0.25)$$

$$\\boxed{A\\approx0.602}$$

Do not substitute 25 directly for $T$.

## Problem 7 — NMR chemical shift

**Question:** A sample signal is $240\\,Hz$ away from the reference in an instrument operating at $60\\,MHz$. Find the chemical shift.

Convert the spectrometer frequency:

$$60\\,MHz=60\\times10^6\\,Hz$$

Use:

$$\\delta=\\frac{\\Delta\\nu}{\\nu_{spectrometer}}\\times10^6$$

$$\\delta=\\frac{240}{60\\times10^6}\\times10^6$$

$$\\boxed{\\delta=4.0\\,ppm}$$

Here $\\Delta\\nu$ is the sample-reference frequency difference.

## 8. Quick method-selection examples

| Observation / data | What to use |
|---|---|
| Wavelength and speed of light are given | $c=\\nu\\lambda$ |
| Frequency is given and photon energy is asked | $E=h\\nu$ |
| Concentration, path length and absorptivity are given | $A=\\varepsilon lc$ |
| Percentage transmittance is given | $A=-\\log_{10}T$ after converting to a fraction |
| NMR frequency difference and instrument frequency are given | Chemical-shift equation |
| IR wavelength is given in micrometres | Convert to cm, then take reciprocal |

## 9. Practice problems

1. Calculate frequency for wavelength $500\\,nm$.
2. Calculate photon energy for frequency $4.0\\times10^{14}\\,Hz$.
3. Find the wavenumber for wavelength $10\\,\\mu m$.
4. Find absorbance if $\\varepsilon=200\\,L\\,mol^{-1}\\,cm^{-1}$, $l=1\\,cm$ and $c=0.010\\,mol\\,L^{-1}$.
5. Find absorbance when transmittance is $10\\%$.
6. Find NMR chemical shift when $\\Delta\\nu=300\\,Hz$ and spectrometer frequency is $75\\,MHz$.

### Answers

1. $6.0\\times10^{14}\\,Hz$.
2. $2.65\\times10^{-19}\\,J$ per photon.
3. $1000\\,cm^{-1}$.
4. $2.0$.
5. $1.0$.
6. $4.0\\,ppm$.

## 10. Exam checklist

- Write the formula before substituting.
- Convert all quantities into compatible units.
- Show at least one substitution step.
- Include the correct unit in the final answer.
- State whether the energy is per photon or per mole of photons.
