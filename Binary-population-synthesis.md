References about binary population synthesis models go here. Currently, many codes including binaries are based on the observations compiled by [Moe & di Stefano (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJS..230...15M/abstract). There is a detailed discussion in [Stanway & Elridge (2023)](https://ui.adsabs.harvard.edu/abs/2023MNRAS.522.4430S/abstract) of the stellar mass above which a population fully samples a distribution of binaries; this may be useful to decide/recommend when pre-computed populations should be used versus when an IMF and distribution of binaries should be sampled. 

***
## POSYDON
Reference paper: To add (Claude) <br>
User manual: https://posydon.org/docs/v1.0.0/index.html <br>

Single star model: Interpolation from grid of MESA models <br>

Pre-computed SSP: Yes (?) - Single system pre-computed models <br>
IMF: M1 between 6.2 and 120 MSun <br>
Binary fraction: N/A <br>
Mass ratio distribution: Uniform, 0.05-0.95 <br>
Period distribution: Log-uniform over P [days] = 0.7 -  6105 <br>
Eccentricity distirbution: Circular orbits only <br>

Luminosity: Bolometric luminosity <br>
Mass loss rate: From change in mass (?) <br>
SN rate: ? <br>
Yields: None
***
## BPASS
**Reference paper**: [Eldridge, Stanway et al. (2017)](https://ui.adsabs.harvard.edu/abs/2017PASA...34...58E/abstract), [Stanway & Eldridge (2018)](https://ui.adsabs.harvard.edu/abs/2018MNRAS.479...75S/abstract) for v2.2 (which incorporates the mass-dependent binary fraction and properties from [Moe & di Stefano 2017](https://ui.adsabs.harvard.edu/abs/2017ApJS..230...15M/abstract)), and [Byrne et al. (2022)](https://ui.adsabs.harvard.edu/abs/2022MNRAS.512.5329B/abstract) for v2.3 <br>
**Webiste**: https://bpass.auckland.ac.nz/index.html <br>
**User manual**: [BPASS v2.1](https://bpass.auckland.ac.nz/8/files/bpassv2_1_manual.pdf) <br>
*BPASS data can be accessed directly from Python with [Hoki](https://ui.adsabs.harvard.edu/abs/2020JOSS....5.1987S/abstract)*

**Single star model**: STARS, originally based on the 1D models by [Eggleton 1971](https://ui.adsabs.harvard.edu/abs/1971MNRAS.151..351E/abstract). The version used in BPASS is from [Elridge, Izzard & Tout (2008)](https://ui.adsabs.harvard.edu/abs/2008MNRAS.384.1109E/abstract) (*I will add details - Claude*) <br>
During the evolution of the primary, the companion is evolved with the rapid single star stellar evolution models of [Hurley et al. (2002)](https://ui.adsabs.harvard.edu/abs/2002MNRAS.329..897H/abstract). 

**Pre-computed stellar population**: Yes <br>
*See overview in table below, taken from the BPASS v2.1 reference paper. For each initial Z, X and Y are calculated from X = 0.75 − 2.5Z and
Y = 0.25 + 1.5Z.*

<img width="1036" alt="Screenshot 2024-11-03 at 13 22 07" src="https://github.com/user-attachments/assets/4418f76d-af80-4497-855f-596d1dfd4351"> <br>

IMF: -1.3 for 0.1-0.5 MSun, ​﻿-2.35 for 0.5-300 MSun​ <br>
Binary fraction: 100% at all masses, can be diluted with single stars if needed <br>
Mass ratio distribution: Uniform from 0.1 to 0.9 <br>
Period distribution: Log-uniform over log (P [days]) = 0 - 4 <br>
Eccentricity distirbution: Circular orbits only <br>

Luminosity: SED and ionizing flux — are bolometric luminosities available? <br>
**Mass loss rate**: Wind mass loss rates for OB and WR winds, no AGB winds <br>
* [Vink, de Koter, & Lamers (2001)](https://ui.adsabs.harvard.edu/abs/2001A%26A...369..574V/abstract) for OB stars and their metallicity dependence <br>
* [Nugis & Lamers (2000)](https://ui.adsabs.harvard.edu/abs/2000A%26A...360..227N/abstract) for WR stars, identified if surface hydrogen abundance below 40% and temperature above 10^4 K, same metallicity dependence as above <br>
* [De Jager, Nieuwenhuijzen, & van der Hucht (1988)](https://ui.adsabs.harvard.edu/abs/1988A%26AS...72..259D/abstract) for stars with spectral types A and later <br>
* ABG winds added in v2.2, see Section 2.1 of [Stanway & Eldridge (2018)](https://ui.adsabs.harvard.edu/abs/2018MNRAS.479...75S/abstract)<br/>

**SN rate**: Core-collapse SN rate (?) - Optimized to calculate CC SNe; also provides rates from type Ia SNe but state that they are not the most precise <br>
* CCSNe take place if the CO core mass is above 1.38 MSun and the total stellar mass above 1.5 MSun <br>
* Remnant mass calculated from the amount of mass than can be unbound with 10^51 ergs of energy; NSs are assumed to have a mass of 1.4 MSun and BHs to have a mass above 3 MSun <br>
* If the He core mass is between 64 and 133 MSun, a PISN SNe is assumed and there is no remnant ([see Heger & Woolsey 2002](https://ui.adsabs.harvard.edu/abs/2002ApJ...567..532H/abstract)) <br/>
Yields: X, Y , X yields from SN and winds
***
## COMPAS
Reference paper: To add (Claude) <br>
User manual: [COMPAS](https://compas.readthedocs.io/en/latest/) <br>

Single star model: SSE (Hurley et al. 2000)  <br>

Pre-computed SSP: Yes (?) - Single system pre-computed models <br>
IMF: Up to 150 MSun, default grid starts at 6 MSun <br>
Binary fraction: 100% at all masses, can be diluted with single stars if needed <br>
Mass ratio distribution: Uniform, 0.01-1.0  <br>
Period distribution: Log-uniform in semi-major axis, over a [AU] = 0.01-1000 <br>
Eccentricity distirbution: Initially circular orbits only for default, other distributions available <br>

Luminosity: Bolometric luminosity <br>
Mass loss rate: For SSE, from change in mass. For BSE, from output file. <br>
SN rate: - <br>
Yields: None
***
## binary_c
Reference paper: To add (Claude) <br>
User manual: [binary_c](https://binary_c.gitlab.io/binary_c.html) <br>

Single star model: Based on a modified version of SSE (Hurley et al. 2000)  <br>

Pre-computed SSP: No (?) <br>

Luminosity: Bolometric luminosity <br>
Mass loss rate: From change in mass <br>
SN rate: - <br>
Yields: Full nucleosynthesis
***
## SeBa
Reference paper: To add (Claude) <br>
User manual: [README](https://github.com/amusecode/SeBa) <br>

Single star model: Based on Eggleton’s models  <br>

Pre-computed SSP: No <br>

Luminosity: Bolometric luminosity <br>
Mass loss rate: From change in mass <br>
SN rate: - <br>
Yields: None
