References about binary population synthesis models go here. Currently, most codes including binaries are based on the observations compiled by [Moe & di Stefano (2017)](https://ui.adsabs.harvard.edu/abs/2017ApJS..230...15M/abstract).

***
## POSYDON
Reference paper: To add (Claude) <br>
User manual: https://posydon.org/docs/v1.0.0/index.html <br>
Pre-computed SSP: Yes (?) - Single system pre-computed models <br>
Single star model: Interpolation from grid of MESA models <br>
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
Reference paper: [Elridge, Stanway et al. 2017](https://ui.adsabs.harvard.edu/abs/2017PASA...34...58E/abstract) <br>
User manual: [BPASS v2.1](https://bpass.auckland.ac.nz/8/files/bpassv2_1_manual.pdf) <br>
Pre-computed SSP: Yes <br>
Single star model: Cambridge Stellar Evolution Code (STARS, 1D). Based on Eggleton’s models. <br>
IMF: -1.3 for 0.1-0.5 MSun, ​﻿-2.35 for 0.5-300 MSun​ <br>
Binary fraction: 100% at all masses, can be diluted with single stars if needed <br>
Mass ratio distribution: Uniform from 0.1 to 0.9 <br>
Period distribution: Log-uniform over log (P [days]) = 0 - 4 <br>
Eccentricity distirbution: Circular orbits only <br>
Luminosity: SED and ionizing flux — are bolometric luminosities available? <br>
Mass loss rate: Enerngy output from winds <br>
SN rate: Core-collapse SN rate <br>
Yields: X, Y , X yields from SN and winds
***
## COMPAS
Reference paper: To add (Claude) <br>
User manual: [COMPAS](https://compas.readthedocs.io/en/latest/) <br>
Pre-computed SSP: Yes (?) - Single system pre-computed models <br>
Single star model: SSE (Hurley et al. 2000)  <br>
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
Pre-computed SSP: No (?) <br>
Single star model: Based on a modified version of SSE (Hurley et al. 2000)  <br>
IMF: Upper mass limit? <br>
Binary fraction: - <br>
Mass ratio distribution: -  <br>
Period distribution: - <br>
Eccentricity distirbution: - <br>
Luminosity: Bolometric luminosity <br>
Mass loss rate: From change in mass <br>
SN rate: - <br>
Yields: Full nucleosynthesis
***
## SeBa
Reference paper: To add (Claude) <br>
User manual: [README](https://github.com/amusecode/SeBa) <br>
Pre-computed SSP: No <br>
Single star model: Based on Eggleton’s models  <br>
IMF: Up to 1000 MSun <br>
Binary fraction: - <br>
Mass ratio distribution: - <br>
Period distribution: - <br>
Eccentricity distirbution: - <br>
Luminosity: Bolometric luminosity <br>
Mass loss rate: From change in mass <br>
SN rate: - <br>
Yields: None
