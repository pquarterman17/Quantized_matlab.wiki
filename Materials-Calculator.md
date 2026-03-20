# Materials Calculator

`materialsCalcGUI` is a standalone materials science calculator with 13 tabs covering unit conversions, crystallography, electrical and semiconductor properties, thin film calculations, X-ray/neutron scattering, superconductor physics, optics, vacuum technology, electrochemistry, multilayer design, and a periodic table with a favorites system for saving frequent calculations.

```matlab
materialsCalcGUI                  % launch interactive GUI
api = materialsCalcGUI();         % headless API for scripts/tests
api.close()
```

<!-- screenshot: materialsCalcGUI main window showing all 13 tabs -->

---

## Tabs

### 1. Unit Converter

Convert between common lab units across energy, wavelength, field strength, magnetic moment, temperature, angle, and length. The converter handles non-linear mappings such as energy ↔ wavelength automatically.

```matlab
api.convert(1,    'eV',  'nm')   % 1 eV → wavelength in nm (~1239.8)
api.convert(1e4,  'Oe',  'T')    % 10 000 Oe → 1 T
api.convert(300,  'K',   'C')    % 300 K → 26.85 °C
```

<!-- screenshot: Unit Converter tab with energy-wavelength conversion filled in -->

Backend: `+calc/unitConvert.m`

---

### 2. Crystal

Lattice parameter calculations for all seven crystal systems. Computes d-spacing from Miller indices, lists allowed reflections for a given lattice type, and supports CIF file import for direct structure input.

```matlab
api.calcDSpacing(3.905, 1, 1, 0)        % cubic d-spacing for SrTiO3 (110) → 2.760 Å
api.calcPlaneSpacings(5.431, 'F')        % FCC Si: list all allowed (hkl) with d-spacing
```

**What is calculated:**
- d-spacing from (h k l) and lattice parameters for cubic, tetragonal, orthorhombic, hexagonal, rhombohedral, monoclinic, and triclinic systems
- Systematic-absence rules for Bravais lattice types P, I, F, A, B, C, R
- Inter-planar angles and zone axes
- Structure factors (when element positions are supplied via CIF)

<!-- screenshot: Crystal tab showing allowed reflections for FCC Si -->

Package: `+calc/+crystal/` (13 functions)
CIF support: `+calc/importCIF.m`, `+calc/crystalCache.m`

---

### 3. Electrical

Resistivity, sheet resistance, Hall coefficient, and conductivity calculations for thin film and bulk conductors.

**What is calculated:**
- Sheet resistance R□ from resistivity and thickness
- Four-point probe correction factors
- Hall mobility and carrier concentration from Hall voltage
- Temperature-dependent resistivity (Bloch-Gruneisen model)
- Conversion between resistivity (Ω·m), sheet resistance (Ω/□), and conductivity (S/m)

<!-- screenshot: Electrical tab with sheet resistance calculation -->

Package: `+calc/+electrical/` (5 functions)

---

### 4. Semiconductor

Band gap, carrier concentration, Fermi level, mobility, and junction physics for common semiconductor materials.

**What is calculated:**
- Intrinsic carrier concentration n_i(T)
- Fermi level position (intrinsic, doped, degenerate)
- Effective density of states (N_C, N_V)
- Carrier mobility vs. temperature and doping (empirical models)
- p-n junction built-in potential and depletion width
- Optical absorption edge and band gap vs. temperature (Varshni equation)

<!-- screenshot: Semiconductor tab with Si carrier concentration at 300 K -->

Package: `+calc/+semiconductor/` (12 functions)

---

### 5. Thin Film

Thickness and composition estimates from deposition parameters, ion beam calculations, and sputtering.

**What is calculated:**
- Film thickness from deposition rate and time
- Dose-to-concentration conversion (atoms/cm² ↔ at.%)
- Sputtering yield and sputter rate from ion beam parameters
- Projected range and straggle for ion implantation (SRIM-tabulated values for common material/ion pairs)
- Areal density from thickness and material density

```matlab
% Example: estimate projected range for 100 keV Ar in SiO2
% (use the Thin Film tab, Ion Beam sub-panel)
```

<!-- screenshot: Thin Film tab with ion beam projected range panel -->

Package: `+calc/+thinFilm/` (9 functions, including `doseToConcentration.m`, `projectedRange.m`, `sputterRate.m`)

---

### 6. X-ray / Neutron

Scattering length density (SLD), Q ↔ 2θ conversion, absorption, and critical angle calculations for reflectometry and diffraction experiment design.

```matlab
api.calcNeutronSLD('SrTiO3', 5.12)       % neutron SLD for STO at bulk density
api.calcXraySLD('Si', 2.33)              % X-ray SLD for Si
api.calcQToTwoTheta(2.0, 1.5406)         % Q (Å⁻¹) → 2θ (°) at Cu Kα
```

**What is calculated:**
- Neutron SLD from chemical formula and density (using tabulated bound coherent scattering lengths)
- X-ray SLD from formula and density (using atomic form factors at 8.04 keV / Cu Kα by default; energy-tunable)
- X-ray attenuation length and absorption
- Critical angle for total external reflection (neutron and X-ray)
- Q ↔ 2θ ↔ d-spacing conversions for any wavelength
- Contrast match point for deuterated solvents (neutron)
- Anomalous scattering corrections f', f'' near absorption edges

<!-- screenshot: X-ray/Neutron tab with SLD calculation for SrTiO3 -->

Package: `+calc/+xrayNeutron/` (11 functions)

---

### 7. Superconductor

BCS and Ginzburg-Landau parameters for common type-I and type-II superconductors.

```matlab
api.calcLondonDepth('Nb', 4.2)           % London penetration depth λ_L at 4.2 K
api.calcCriticalFields('Nb', 4.2)        % Hc1, Hc2, Hc at 4.2 K (T)
```

**What is calculated:**
- London penetration depth λ_L(T) = λ_L(0) / √(1 − (T/T_c)⁴)
- Coherence length ξ(T) = ξ(0) / √(1 − T/T_c)
- Lower (H_c1) and upper (H_c2) critical fields vs. temperature
- Ginzburg-Landau parameter κ = λ/ξ (type-I/II boundary at κ = 1/√2)
- BCS gap parameter Δ(T) and Δ(0) = 1.764 k_B T_c
- Superfluid density ρ_s(T)

Material database includes: Nb, Pb, Al, Sn, In, V, NbN, YBCO, MgB2, and user-entered T_c / λ_0 / ξ_0.

<!-- screenshot: Superconductor tab showing Nb critical fields vs temperature -->

Package: `+calc/+superconductor/` (6 functions)

---

### 8. Optics

Optical thin film calculations using the transfer matrix method (TMM), Fresnel coefficients, and interference.

**What is calculated:**
- Snell's law refraction angle for any n_1 → n_2 interface
- Brewster angle for p-polarization
- Fresnel reflection and transmission coefficients (r_s, r_p, t_s, t_p)
- Reflectance and transmittance (R, T) vs. angle and wavelength
- Thin film interference (single-layer anti-reflection coating, resonance condition)
- Transfer matrix method for N-layer stacks: R(λ), T(λ), phase
- Optical path length and group delay

<!-- screenshot: Optics tab with TMM reflectance spectrum for a multilayer -->

Package: `+calc/+optics/` (7 functions)

---

### 9. Vacuum

Vacuum system design and gas load calculations for high-vacuum and ultra-high-vacuum environments.

**What is calculated:**
- Mean free path λ = k_B T / (√2 π d² P) as a function of gas species and pressure
- Knudsen number and flow regime (viscous, transitional, molecular)
- Pumping speed required to achieve a target pressure given outgassing rate
- Throughput and conductance of tubes, orifices, and elbows
- Outgassing rate estimates for common materials (stainless steel, Cu, Al)
- Gas load from virtual leaks and permeation

<!-- screenshot: Vacuum tab with mean free path vs pressure plot -->

Package: `+calc/+vacuum/` (6 functions)

---

### 10. Electrochemistry

Electrochemical thermodynamics and kinetics calculations for thin film and corrosion applications.

**What is calculated:**
- Nernst equation: equilibrium potential E = E° − (RT/nF) ln Q
- Butler-Volmer current density vs. overpotential (exchange current density, transfer coefficient)
- Double layer capacitance (Helmholtz and Gouy-Chapman-Stern models)
- Tafel slope (b = RT / αnF × ln 10) and extraction from log i vs. η
- EIS impedance for Randles cell (R_s, C_dl, R_ct, Warburg element)

<!-- screenshot: Electrochemistry tab showing Butler-Volmer curve -->

Package: `+calc/+electrochemistry/` (5 functions)

---

### 11. Multilayer

Design and analyze thin film multilayer stacks — useful for neutron/X-ray reflectometry sample design, optical coatings, and magnetic multilayers.

**What is calculated:**
- Layer-by-layer SLD profile (neutron and X-ray) with interface roughness (Nevot-Croce)
- Predicted reflectometry curve from the SLD profile (kinematic and dynamical)
- Bilayer period and superlattice peak positions
- Optical transfer matrix for photonic multilayers

<!-- screenshot: Multilayer tab with SLD profile and predicted reflectivity -->

---

### 12. Periodic Table

Interactive periodic table with element properties. Click any element to display its full property set.

**Properties shown per element:**
- Atomic number, symbol, name, group, period, block
- Atomic mass, density, melting/boiling point
- Electronegativity, ionization energies, electron affinity
- Crystal structure and lattice parameters
- Neutron scattering lengths (b_coh, b_inc, σ_abs)
- X-ray atomic form factor f at Cu Kα

<!-- screenshot: Periodic Table tab with Nb selected and properties panel visible -->

Backend: `+calc/elementData.m`

---

### 13. Favorites

Save frequently used calculation results for quick access across sessions. Results are tagged with a name, source tab, value, and unit string (supports LaTeX for display).

```matlab
api.addFavorite('STO SLD',  'X-ray/Neutron', '3.54e-6',  '\mathrm{SLD}')
api.addFavorite('Nb λ_L',   'Superconductor', '39',       '\mathrm{nm}')
api.getFavorites()   % returns struct array: .name .category .value .unit
```

Favorites persist across MATLAB sessions and can be exported to a `.mat` file.

<!-- screenshot: Favorites tab with several saved SLD and superconductor values -->

---

## Supporting Infrastructure

| File | Role |
|------|------|
| `+calc/constants.m` | Physical constants: h, ℏ, c, e, k_B, N_A, μ_0, r_e, b_n |
| `+calc/unitConvert.m` | Conversion engine used by the Unit Converter tab |
| `+calc/elementData.m` | Periodic table data: mass, density, scattering lengths, form factors |
| `+calc/importCIF.m` | Parse Crystallographic Information Files (.cif) for crystal input |
| `+calc/crystalCache.m` | LRU cache for parsed CIF data — avoids repeated file reads |
| `+calc/+substrates/` | Common substrate properties (STO, MgO, Si, Al₂O₃, LaAlO₃, …) |
| `+calc/+magnetic/` | Demagnetization factors, Langevin function, Brillouin function, spin-wave dispersion |

---

## Full API Reference

```matlab
api = materialsCalcGUI();

% Unit Converter
api.convert(value, fromUnit, toUnit)

% Crystal
api.calcDSpacing(a, h, k, l)                  % cubic; overloaded for other systems
api.calcPlaneSpacings(a, latticeType)          % latticeType: 'P','I','F','A','B','C','R'

% X-ray/Neutron
api.calcNeutronSLD(formula, density)           % formula e.g. 'SrTiO3', density in g/cm³
api.calcXraySLD(formula, density)
api.calcQToTwoTheta(Q, wavelength)             % Q in Å⁻¹, wavelength in Å

% Superconductor
api.calcLondonDepth(material, T)              % material: string name or struct with Tc/lambda0
api.calcCriticalFields(material, T)

% Favorites
api.addFavorite(name, category, value, unit)  % value is a string; unit may be LaTeX
api.getFavorites()                             % returns struct array

api.close()
```

---

## Running the Tests

```matlab
runAllTests(Group="xrayneutron")     % X-ray/Neutron module (test_calc_xrayneutron.m)
runAllTests(Group="superconductor")  % superconductor module (test_superconductor.m)
runAllTests(Group="cif")             % CIF parser and crystal cache (test_cif_parser.m)
```

Individual suites:
```matlab
run tests/test_calc_xrayneutron
run tests/test_superconductor
run tests/test_cif_parser
```
