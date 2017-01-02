Constants are supplied by the parser. They are identified with a `&` prefix, e.g. `&pi`. They return a number when evaluated.

**\*Remark**: Even if the input constant is not supplied. It is still considered a constant syntax if it fits the lexing criteria and will throw an error stating the constant is not found.

### Example

```
> &pi*2
=6.283185307
```

### List of constants

|Constants|Description|
|---------|-----------|
|pi|pi<br>`3.1415926535897932385 -`|
|exp|Euler's number<br>`2.7182818284590452354 -`|
|m_p|Proton mass<br>`1.67262171E-27 kg`|
|m_n|Neutron mass<br>`1.67492728E-27 kg`|
|m_e|Electron mass<br>`9.1093826E-31 kg`|
|m_mu|Muon mass<br>`1.8835314E-28 kg`|
|a_0|Bohr radius<br>`5.291772108E-11 m`|
|h|Planck constant<br>`6.6260693E-34 Js`|
|mu_N|Nuclear magneton<br>`5.05078343E-27 J/T`|
|mu_B|Bohr magneton<br>`9.27400949E-24 J/T`|
|h_stroke|Planck constant, rationalized<br>`1.05457168E-34 Js`|
|alpha|Fine-structure constant<br>`0.007297352568 -`|
|r_e|Classical electron radius<br>`2.817940325E-15 m`|
|lambda_c|Compton wavelength<br>`2.426310238E-12 m`|
|gamma_p|Proton gyromagnetic ratio<br>`267522205 1/s/T`|
|lambda_cp|Proton Compton wavelength<br>`1.3214098555E-15 m`|
|lambda_cn|Neutron Compton wavelength<br>`1.3195909067E-15 m`|
|R_inf|Rydberg constant<br>`10973931.568525 1/m`|
|u|Atomic mass constant<br>`1.66053886E-27 kg`|
|mu_p|Proton magnetic moment<br>`1.41060671E-26 J/T`|
|mu_e|Electron magnetic moment<br>-9.28476412E-24 J/T`|
|mu_n|Neutron magnetic moment<br>-9.6623645E-27 J/T`|
|mu_mu|Muon magnetic moment<br>-4.49044799E-26 J/T`|
|F|Faraday constant<br>`96485.3383 C/mol`|
|e|Elementary charge<br>`1.60217653E-19 C`|
|N_A|Avogadro constant<br>`1.60217653E-19 1/mol`|
|k|Boltzmann constant<br>`1.3806505E-23 J/K`|
|V_m|Molar volume of ideal gas<br>`0.022413996 m^3/mol`|
|R|Molar gas constant<br>`8.314472 J/mol/K`|
|C_0|Speed of light in vacuum<br>`299792458 m/s`|
|C_1|First radiation constant<br>`3.74177138E-16 Wm^2`|
|C_2|Second radiation constant<br>`0.014387752 mK`|
|sigma|Stefan-Boltzmann constant<br>`5.670400E-8 Wm^2/K^4`|
|epsilon_0|Electric constant<br>`8.854187817E-12 F/m`|
|mu_0|Magnetic constant<br>`0.0000012566370614 N/A^2`|
|phi_0|Magnetic flux quantum<br>`2.06783372E-15 Wb`|
|g|Standard acceleration of gravity<br>`9.80665 m/s^2`|
|G_0|Conductance quantum<br>`0.00007748091733 S`|
|Z_0|Characteristic impedance of vacuum<br>`376.730313461 Omega`|
|t|Celsius temperature<br>`273.15 K`|
|G|Newtonian constant of gravity<br>`6.6742E-11 m^3/kg/s^2`|
|atm|Standard atmosphere<br>`101325 Pa`|