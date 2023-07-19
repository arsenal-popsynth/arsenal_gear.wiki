  In this page we will detail all of the Mass Loss models employed for stellar wind and SNe mass loss by various stellar population synthesis (SPS) codes as well as stellar evolutionary codes. We provide links to the relevant source material where appropriate.

## Starburst99

In terms of mass loss the main reference here is [Leitherer et al. 1992](https://ui.adsabs.harvard.edu/abs/1992ApJ...401..596L/abstract)
* **Stellar Tracks**: They use the "old" Geneva tracks of [Maeder & Meynet 1988](https://ui.adsabs.harvard.edu/abs/1988A%26AS...76..411M/abstract) and [Maeder 1990](https://ui.adsabs.harvard.edu/abs/1990A%26AS...84..139M/abstract)
* **OB Stars**: 
    * Use Equations 1 & 2 of [Leitherer et al. 1992](https://ui.adsabs.harvard.edu/abs/1992ApJ...401..596L/abstract) which are based on fits to their own stellar wind models.
    * They define O & B stars as all stars with $\log_{10}\left( T_{\rm eff}/{\rm K}\right)> 3.9$ and $X>0.4$ where $X$ is the surface Hydrogen mass fraction
* **LBV Stars**:
    * $\dot{M} = 10^{-3.9}$ $M_{\odot}$ ${\rm yr}^{-1} \left(Z/Z_{\odot}\right)^{0.8}$ and $V_w = 200$ ${\rm km/s} \left(Z/Z_{\odot}\right)^{0.13}$
    * Define LBV Stars by $3.75 < \log_{10}\left( T_{\rm eff}/{\rm K}\right)> 4.4$ and $\log_{10}\left( \dot{M}/M_{\odot}/{\rm yr}\right)> -3.5$ in the M90 Tracks.
    * They also tested the mass loss prescriptions of [de Jager 1988](https://ui.adsabs.harvard.edu/abs/1988A%26AS...72..259D/abstract) which are empirical and meant to be used over the whole CMD.
* **RSG Stars**:
    * Defined a $\log_{10}\left( T_{\rm eff}/{\rm K}\right) < 3.9$ unless it's an LBV as above
    * $\dot{M}$ from Reimers 1975 (given as Eq. 5 in Leitherer et al. 1992)
    * $V_w = 200$ ${\rm km/s} \left(Z/Z_{\odot}\right)^{0.13}$
* **WR Stars**:
    * Defined by $\log_{10}\left( T_{\rm eff}/{\rm K}\right) > 4.4$ and $X<0.4$
    * Classification into types using [Smith & Hummer 1988](https://ui.adsabs.harvard.edu/abs/1988MNRAS.230..511S/abstract) and [Smith & Maeder 1991](https://ui.adsabs.harvard.edu/abs/1991A%26A...241...77S/abstract) for WC types and [Conti, Leep, & Perry 1983](https://ui.adsabs.harvard.edu/abs/1983ApJ...268..228C/abstract) for WN types
    * $\dot{M}$ for different types comes from [van der Hucht et al. 1986](https://ui.adsabs.harvard.edu/abs/1986A%26A...168..111V/abstract)
    * $V_w$ for different types comes from [Prinja 1990](https://ui.adsabs.harvard.edu/abs/1990ApJ...361..607P/abstract)
* **Supernovae**:
    * All stars above $8 M_{\odot}$ explode as SN at the end of their lives according to the M90 tracks
    * Each SN gets $10^{51}$ ergs in energy
    * The ejecta mass is given by the mass of the star at the end of central carbon burning (according to the M90 tracks) with an assumed remnant mass of 1.4 $M_{\odot}$ taken out



## SLUG
References: on SLUG overall are [Paper I](https://ui.adsabs.harvard.edu/abs/2012ApJ...745..145D/abstract), [Paper II](https://ui.adsabs.harvard.edu/abs/2014MNRAS.444.3275D/abstract), [Paper III](https://ui.adsabs.harvard.edu/abs/2015MNRAS.452.1447K/abstract), and [Paper IV](https://ui.adsabs.harvard.edu/abs/2019MNRAS.482.3550K/abstract)

SLUG seems to really be mostly focused on observers and the radiation budget but Jeong-Gyu found winds mentioned in [this commit](https://bitbucket.org/krumholz/slug2/commits/a0065beb2761d9c789e14108299639310d3edb5c) to the SLUG2 bitbucket repository which is from July of 2022, more recent than any of the above papers. Looks like the implementation is [here](https://bitbucket.org/krumholz/slug2/src/a0065beb2761d9c789e14108299639310d3edb5c/src/tracks/slug_tracks_mist.cpp). Basically, they just follow the default MIST prescription. MIST gets the mass loss right but doesn’t really care about the wind velocity being correct (it is mostly correct in the optically thick wind regime) so there are some additions to deal with the wind velocity, detailed below.

* **Stellar Tracks**: They use MIST (talked about further below)
* **AGB & RGB Stars**: Uses MIST mass loss from empirical values given by [Reimers 1975](https://ui.adsabs.harvard.edu/abs/1975MSRSL...8..369R/abstract) & [Bloecker 1995](https://ui.adsabs.harvard.edu/abs/1995A%26A...297..727B/abstract) with wind velocities from [Elitzur & Ivezic 2001](https://ui.adsabs.harvard.edu/abs/2001MNRAS.327..403E/abstract)
* **OB Stars**:
    * Uses [Vink et al. 2000](https://ui.adsabs.harvard.edu/abs/2000A%26A...362..295V/abstract), [2001](https://ui.adsabs.harvard.edu/abs/2001A%26A...369..574V/abstract) with $V_w \propto Z^{0.13}$ 
    * As with everyone else, their implementation assumes $\Gamma_e = 0.434$ for calculating the effective temperature of the bi-stability jump according to Equation 15 of Vink et al. 2001. rather than taking into account the variation of $\Gamma_e$ over the CMD
* **WR Stars**:
    * Decide whether or not its a WR based on the MIST flag which according to [Choi et al. 2016](https://ui.adsabs.harvard.edu/abs/2016ApJ...823..102C/abstract) is basically the SB99 decision except $T_{\rm eff} > 10\, {\rm kK}$).
    * They calculate the velocity by using the MIST $\dot{M}$ and setting the wind momentum to $L_{\rm bol}/c$. MIST mass loss come from the empirical [Nugis & Lamers 2000](https://ui.adsabs.harvard.edu/abs/2000A%26A...360..227N/abstract).
* **Supernovae**:
    * Doesn’t seem to be directly talked about in SLUG but [Gentry, Madau, & Krumholz 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.492.1243G/abstract) uses SLUG to do stochastic sampling and implement SN feedback following the Geneva ([Ekström et al. 2012](https://ui.adsabs.harvard.edu/abs/2012A%26A...537A.146E/abstract)) stellar tracks for all stars more massive than $8\, M_{\odot}$. They get explosion masses and yields from [Woosley & Heger 2007](https://ui.adsabs.harvard.edu/abs/2007PhR...442..269W/abstract)

## BoOST

The [GRIFFIN Project](https://ui.adsabs.harvard.edu/abs/2023MNRAS.522.3092L/abstract) uses the Bonn Optimized Stellar Tracks (BoOST) described in [Szécsi et al. 2022](https://ui.adsabs.harvard.edu/abs/2022A%26A...658A.125S/abstract) which takes special care in tracking the evolution of massive stars. They only look at stars with masses between 9-500 solar masses. Actually, they have their own SPS code that they call `SYNSTARS` which might be worth checking out  (also detailed in the BoOST paper).