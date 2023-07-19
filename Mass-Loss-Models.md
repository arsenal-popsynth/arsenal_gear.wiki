  In this page we will detail all of the Mass Loss models employed for stellar wind and SNe mass loss by various stellar population synthesis (SPS) codes as well as stellar evolutionary codes. We provide links to the relevant source material where appropriate.

### Starburst99

In terms of mass loss the main reference here is [Leitherer et al. 1992](https://ui.adsabs.harvard.edu/abs/1992ApJ...401..596L/abstract)
* **Stellar Tracks**: They use the "old" Geneva tracks of [Maeder & Meynet 1988](https://ui.adsabs.harvard.edu/abs/1988A%26AS...76..411M/abstract) and [Maeder 1990](https://ui.adsabs.harvard.edu/abs/1990A%26AS...84..139M/abstract)
* **OB Stars**: 
    * Use Equations 1 & 2 of [Leitherer et al. 1992](https://ui.adsabs.harvard.edu/abs/1992ApJ...401..596L/abstract) which are based on fits to their own stellar wind models.
    * They define O & B stars as all stars with $\log_{10}\left( T_{\rm eff}/{\rm K}\right)> 3.9$ and $X>0.4$ where $X$ is the surface Hydrogen mass fraction
* **LBV Stars**:
    * $\dot{M} = 10^{-3.9}$ $M_{\odot}$ ${\rm yr}^{-1} \left(Z/Z_{\odot}\right)^{0.8}$ and $V_w = 200$ ${\rm km/s} \left(Z/Z_{\odot}\right)^{0.13}$
    * Define LBV Stars by $3.75 < \log_{10}\left( T_{\rm eff}/{\rm K}\right)> 4.4$ and $\log_{10}\left( \dot{M}/M_{\odot}/{\rm yr}\right)> -3.5$ in the M90 Tracks.
    * They also tested the mass loss prescriptions of [de Jager 1988](https://ui.adsabs.harvard.edu/abs/1988A%26AS...72..259D/abstract) which are empirical and meant to be used over the whole CMD.