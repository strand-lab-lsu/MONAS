<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/monas-logo-white.svg">
  <img src="logo/monas-logo-color.svg" alt="MONAS: Microdosimetry-based modeling for RBE assessment" width="420">
</picture>

# MONAS
## Standalone
C++ toolkit that calculates cell survival and dose dependent RBE from microdosimetric spectrum from TOPAS MC simulation. 
This is NOT an extension of TOPAS, therefore this should be compiled and run in a separate "build" folder by following the instructions on [standalone/README.md](standalone/README.md).
This version was updated in July 2024 and contains the most recent implementation available for the GSM2 model.

## Topas Extension
Topas extension which is called at the end of the TOPAS MC simulation. It takes the TOPAS simulated y-spectrum to calculate cell survival and RBE.

## How to cite
If you use MONAS in your work, please cite:

Cartechini G, Missiaggia M, Scifoni E, La Tessa C, Cordoni FG. Integrating microdosimetric in vitro RBE models for particle therapy into TOPAS MC using the MicrOdosimetry-based modeliNg for RBE ASsessment (MONAS) tool. *Physics in Medicine & Biology* 69 (2024) 045005. https://doi.org/10.1088/1361-6560/ad1d66
