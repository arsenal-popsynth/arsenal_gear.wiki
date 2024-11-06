References about binary population synthesis models go here. Currently, many codes including binaries are based on the observations compiled by [Moe & di Stefano (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJS..230...15M/abstract). There is a detailed discussion in [Stanway & Elridge (2023)](https://ui.adsabs.harvard.edu/abs/2023MNRAS.522.4430S/abstract) of the stellar mass above which a population fully samples a distribution of binaries; this may be useful to decide/recommend when pre-computed populations should be used versus when an IMF and distribution of binaries should be sampled. 

Editorial note (Claude): Looking over the list of codes, I think our default/recommended choice should be BPASS for a fully sampled population and POSYDON for populations where we evolve a list of stars/systems.

***
## POSYDON
***Output optimized for compact objects and gravitational waves*** <br>
Reference paper: [Fragos et al. (2023)](https://ui.adsabs.harvard.edu/abs/2023ApJS..264...45F/abstract), [Andrews et al. (2024, pre-print)](https://ui.adsabs.harvard.edu/abs/2024arXiv241102376A/abstract) (in preparation) includes different metallicities <br>
User manual: [POSYDON v1.1.0](https://posydon.org/docs/v1.0.0/index.html) <br>

**Single star model**: Interpolation from grid of [MESA](https://ui.adsabs.harvard.edu/abs/2019ApJS..243...10P/abstract) models<br>

**Pre-computed SSP**: The population from the code release paper nominally available (see [website](https://posydon.org/docs/v1.0.0/data/data.html)) but the page is under construction. POSYDON can also be used to generate our own population from the available models. The default parameters are described below.<br>
**IMF**: [Kroupa (2001)](https://ui.adsabs.harvard.edu/abs/2001MNRAS.322..231K/abstract) IMF between 7 and 150 MSun for the primary<br>
**Binary fraction**: N/A (it may implicitly be set to 100%, to check if we use available data) <br>
**Mass ratio distribution**: Uniform from 0 to 1 (down to 0.35 MSun) <br>
**Period distribution**: Power-law over P [days] = 0.7 -  6105 scaling as *P<sup>-0.45</sup>* ([Sana et al. 2013](https://ui.adsabs.harvard.edu/abs/2013A%26A...550A.107S/abstract))<br>
**Eccentricity distribution**: Circular orbits only <br>

**Luminosity**: Bolometric luminosity from the stars objects <br>
**Mass loss rate**: From change in mass (?) <br>
* Use the MESA Dutch scheme for stars initially more massive than 8 MSun or hotter than 12,000 K: [De Jager et al. (1988)](https://ui.adsabs.harvard.edu/abs/1988A%26AS...72..259D/abstract) for T<sub>eff</sub> < 10,000 K, [Vink et al. (2001)](https://ui.adsabs.harvard.edu/abs/2001A%26A...369..574V/abstract) for T<sub>eff</sub> > 11,000 K, and interpolating between <br>

**SN rate**: Can get SNe from *events* of the binary objects. It may be possible to get them for a full population. <br>
**Yields**: Surface and centre H, He, <sup>12</sup>C, <sup>14</sup>N and <sup>16</sup>O abundances. It may be possible to get more yields from the MESA models, TBD.
***
## BPASS
***Output optimized for SEDs and stellar populations*** <br>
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

**IMF**: See above, new IMFs also available from v2.2 onwards (see [[Stanway & Eldridge 2018](https://ui.adsabs.harvard.edu/abs/2018MNRAS.479...75S/abstract)]) <br>
**Binary fraction**: Using the mass-dependent binary fraction and properties from  [Moe & di Stefano (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJS..230...15M/abstract) from v2.2 onwards; for previous versions, uniform binary fraction of 100% that could be diluted with a single star population. <br>
**Mass ratio distribution**: Mass-dependent *q* distribution (only up to 0.9, with excess twin fraction at 0.9)<br>
**Period distribution**: Mass-dependent *P* distribution over log (P [days]) = 0 - 4 <br>
**Eccentricity distribution**: Circular orbits only <br>

**Luminosity**: SED, ionizing flux, and broadband colours <br>
* For SED, returns total flux in each wavelength bin (gridded from 1 to 100 000 A in 1 A bins) in units of LSun, for stellar populations of ages 1 Myr to 100 Gyr in increments of log (age/yr) = 0.1, assuming a co-eval stellar population of total mass 10^6 MSun (from v2.2 paper)

**Mass loss rate**: Wind mass loss rates for OB and WR winds, no AGB winds <br>
* Get energy injected and yields from winds for each age bin
* [Vink, de Koter, & Lamers (2001)](https://ui.adsabs.harvard.edu/abs/2001A%26A...369..574V/abstract) for OB stars and their metallicity dependence <br>
* [Nugis & Lamers (2000)](https://ui.adsabs.harvard.edu/abs/2000A%26A...360..227N/abstract) for WR stars, identified if surface hydrogen abundance below 40% and temperature above 10^4 K, same metallicity dependence as above <br>
* [De Jager, Nieuwenhuijzen, & van der Hucht (1988)](https://ui.adsabs.harvard.edu/abs/1988A%26AS...72..259D/abstract) for stars with spectral types A and later <br>
* ABG winds added in v2.2, see Section 2.1 of [Stanway & Eldridge (2018)](https://ui.adsabs.harvard.edu/abs/2018MNRAS.479...75S/abstract)<br/>

**SN rate**: Core-collapse SN rate; also provides rates from type Ia SNe but state that they are not the most precise <br>
* Get energy injected and yields from SN for each age bin
* CCSNe take place if the CO core mass is above 1.38 MSun and the total stellar mass above 1.5 MSun <br>
* Remnant mass calculated from the amount of mass than can be unbound with 10^51 ergs of energy; NSs are assumed to have a mass of 1.4 MSun and BHs to have a mass above 3 MSun <br>
* If the He core mass is between 64 and 133 MSun, a PISN SNe is assumed and there is no remnant ([see Heger & Woolsey 2002](https://ui.adsabs.harvard.edu/abs/2002ApJ...567..532H/abstract)) <br/>

**Yields**: X, Y , Z yields from SN and winds (not sure what model used for yields - to check)
***
## COMPAS
***Output optimized for compact objects and gravitational waves*** <br>
**Reference paper**: [Team COMPAS: J. Riley et al. (2022)](https://ui.adsabs.harvard.edu/abs/2022ApJS..258...34R/abstract) <br>
**User manual**: [COMPAS](https://compas.readthedocs.io/en/latest/) <br>

**Single star model**: Based on SSE ([Hurley et al. 2000](https://ui.adsabs.harvard.edu/abs/2000MNRAS.315..543H/abstract)), and extrapolating to larger masses  <br>

**Pre-computed SSP**: Yes (?) - Single system pre-computed models <br>
*Model defaults are described in Table 1 of [the reference paper](https://ui.adsabs.harvard.edu/abs/2022ApJS..258...34R/abstract) <br>
**IMF**: [Kroupa (2001)](https://ui.adsabs.harvard.edu/abs/2001MNRAS.322..231K/abstract) IMF between 7 and 150 MSun for the primary <br>
**Binary fraction**: 100% (single stars also available in the non-default, can be used to dilute)<br>
**Mass ratio distribution**: Uniform from 0 to 1 (down to 0.1 MSun)  <br>
**Period distribution**: Log-uniform in semi-major axis, over a [au] = 0.01-1000 <br>
**Eccentricity distribution**: Initially circular orbits only for default, other distributions available <br>

*"COMPAS calculates and records properties of the stars and/or binary systems such as the ages, masses, stellar radii, effective temperatures, velocities, eccentricities, and separations. The user can specify which properties are recorded and when during the simulation they are reported."* <br>
**Luminosity**: Bolometric luminosity <br>
**Mass loss rate**: For SSE, from change in mass. For BSE, from output file. <br>
* Wind mass loss rates from Vink et al. ([2000](https://ui.adsabs.harvard.edu/abs/2000A%26A...362..295V/abstract), [2001](https://ui.adsabs.harvard.edu/abs/2001A%26A...369..574V/abstract)) <br>

**SN rate**: Can be inferred from evolved population <br>
**Yields**: None
***
## binary_c
***Output optimized for yields*** <br>
Reference paper: [Izzard et al. 2004](https://ui.adsabs.harvard.edu/abs/2004MNRAS.350..407I/abstract), [Izzard et al. 2006](https://ui.adsabs.harvard.edu/abs/2006A%26A...460..565I/abstract) <br>
User manual: [binary_c](https://binary_c.gitlab.io/binary_c.html) <br>
*binary_c can now be [accessed through Python](https://ui.adsabs.harvard.edu/abs/2023JOSS....8.4642H/abstract)*

Single star model: Based on a modified version of SSE ([Hurley et al. 2000](https://ui.adsabs.harvard.edu/abs/2000MNRAS.315..543H/abstract)) <br>

Pre-computed SSP: No (?), but uses SSE/BSE, and should be fast to run <br>

Luminosity: Bolometric luminosity <br>
Mass loss rate: From change in mass <br>
SN rate: - <br>
Yields: Full nucleosynthesis
***
## SeBa
**Reference paper**: Official references are [Portegies Zwart & Verbunt (1996)](https://ui.adsabs.harvard.edu/abs/1996A%26A...309..179P/abstract) and [Toonen, Nelemans & Portegies Zwart (2013)](https://ui.adsabs.harvard.edu/abs/2012A%26A...546A..70T/abstract), however there are several more recent additions to the code <br>
**User manual**: [README](https://github.com/amusecode/SeBa) <br>

**Single star model**: Based on Eggleton’s models  <br>

**Pre-computed SSP**: No <br>

**Luminosity**: Bolometric luminosity <br>
**Mass loss rate**: From change in mass <br>
* Need to parse source code for underlying prescription; for example, the Vink et al. (2000) prescription is used for the winds, but with a pre-factor of 1/3 to account for wind-clumping, following [Björklund et al. 2020](https://ui.adsabs.harvard.edu/abs/2021A%26A...648A..36B/abstract)
**SN rate**: From change in stellar type <br>
**Yields**: None

***
## COSMIC
***Output optimized for compact objects and gravitational waves*** <br>
Reference paper: [Breivik et al. (2020)](https://ui.adsabs.harvard.edu/abs/2020ApJ...898...71B/abstract) <br>
User manual: [Github](https://cosmic-popsynth.github.io/COSMIC/) <br>
*COSMIC is a python package*

**Single star model**: SSE ([Hurley et al. 2000](https://ui.adsabs.harvard.edu/abs/2000MNRAS.315..543H/abstract)), with a modified version of BSE [(Hurley et al. 2002)](https://ui.adsabs.harvard.edu/abs/2002MNRAS.329..897H/abstract) for binary evolution <br>

**Pre-computed SSP**: No <br>

**Luminosity**: Bolometric luminosity for each star <br>
**Mass loss rate**: From change in mass (?) <br>
**SN rate**: Can get SN for each system from log <br>
**Yields**: None

***
## METISSE
***Output optimized for compact objects and gravitational waves*** <br>
**Reference paper**: [Agrawal et al. 2023](https://ui.adsabs.harvard.edu/abs/2023MNRAS.525..933A/abstract) <br>
**User manual**: [Website](https://metisse.readthedocs.io/en/latest/usage_other.html) <br>
*METISSE is not a binary evolution/binary population synthesis code, but a framework to use modern stellar tracks with BSE-based codes (it appears to work with BSE and COSMIC so far)*

**Single star model**: [Agrawal et al. 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.497.4549A/abstract) <br>

**Pre-computed SSP**: No <br>

***
## BSE
**Reference paper**: [Hurley et al. 2002](https://ui.adsabs.harvard.edu/abs/2002MNRAS.329..897H/abstract) <br>
**Website**: [Download from Jarrod HUrley's website](https://astronomy.swin.edu.au/~jhurley/bsedload.html)
*I couldn't find any official user guide, but here is a [quickstart guide](https://web.oapd.inaf.it/mapelli/lecture8_mapelli.pdf) by Michela Mapelli*
