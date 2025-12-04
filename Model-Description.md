# STOCHEM-CRI Model Description
Last updated: 4th December 2025
## STOCHEM-CRI
## Background

STOCHEM-CRI is a Lagrangian tropospheric chemical transport model that divides the troposphere into 50,000 constant‐mass air parcels. The Lagrangian approach, using 3-hourly air parcel advection driven by UK Met Office Global Circulation Model (GCM) winds, allows transport processes and chemical reactions to be treated independently. This enables chemistry timesteps to be determined locally. STOCHEM is an offline model driven by archived meteorological data from the UK Met Office.

The model functions at the atmospheric resolution of the UK Met Office Unified Model (1.25° longitude × 0.83° latitude × 12 uneven vertical levels). Its outputs include pressure, temperature, humidity, interpolated wind data, tropopause height, cloud cover, precipitation, boundary layer height and surface parameters.

## Meteorological Module
### Vertical Coordinate

STOCHEM uses a hybrid vertical coordinate (η) calculated using:

<img width="500" height="85" alt="Screenshot 2025-12-04 at 14 44 27" src="https://github.com/user-attachments/assets/d64c807c-8d83-4b50-ad6d-f11160cbf119" />

P is pressure of an air parcel; Ps is surface pressure; P0 is a reference pressure (1000 hPa); A is a coefficient with dimensions of pressure.

<img width="830" height="282" alt="Screenshot 2025-12-04 at 14 45 18" src="https://github.com/user-attachments/assets/75f3ca5e-9407-49e9-b5d5-e4421ade251b" />

Table 1: A values for the 9 output levels and corresponding pressures/heights is used (from Cooke et al.).

Hybrid vertical coordinates, first described by Simmons and Burridge, are also used in the Met Office Unified Model. Their advantages include “terrain-following” capability, helping avoid layer intersections with terrain and improving realism. Disadvantages arise when modelling at high spatial resolution because hydrostatic balance is assumed.

### Advection Scheme

Archived data provides vertical and horizontal winds every 6 hours. Horizontal flow is interpolated linearly on a 3-hour time step; vertical motion uses a cubic expression. A fourth-order Runge–Kutta scheme computes parcel positions. Arbitrary corrective components are added to account for coarse resolution. Temperature, pressure, and humidity are then updated accordingly.

### Boundary Layer Treatment

Boundary layer height is estimated from temperature and wind fields using two methods:

1. Richardson number method (for stable conditions)

2. Intersection of theoretical and modelled temperature profiles (for unstable conditions)

These approaches are similar to those used in the NAME model.

### Inter-parcel Exchange and Convective Mixing

Although parcels are treated independently during advection, diffusion between parcels occurs in reality. STOCHEM accounts for this by superimposing a fixed Eulerian grid and relaxing parcels toward the grid average (Eulerian mixing). Turbulent mixing in the boundary layer is represented by random displacement of parcel positions. Convective mixing randomly redistributes parcels between the surface and cloud tops. These processes depend on convective cloud top, precipitation rate, and cloud cover.

## Chemical Module
### Gas-phase Chemical Mechanism

This work uses the reduced chemical CRI v2-r5 mechanism. The mechanism is based on species-specific box model simulations and optimisation using the Master Chemical Mechanism (MCM v3.1). Ozone generation is the central organising principle.

Explicit global degradation of all VOCs is computationally impractical; therefore reduced mechanisms are used. These assume that a compound’s ozone-forming potential correlates with its number of reactive bonds.

Chemical processes (formation/loss reactions, photolysis, emissions, deposition, convection, etc.) operate within each air parcel. Although STOCHEM is Lagrangian, model output is mapped back onto a 5° × 5° Eulerian grid with 9 evenly spaced pressure levels. The concentration in each Eulerian grid cell is the average of the Lagrangian parcels contained in it.

Photolysis rates are calculated with:
<img width="654" height="149" alt="Screenshot 2025-12-04 at 14 45 42" src="https://github.com/user-attachments/assets/48d29178-bf79-4535-8d70-7b22b001d85a" />

where F is radiative flux, σ is cross-section, φ is quantum yield.

### Emissions

Emissions are applied during the 5-minute chemistry timestep; if no parcel is present in the relevant Eulerian cell, emissions are stored for the next timestep.

Surface emissions (from oceans, soil, anthropogenic sources, biomass burning) are distributed using 5° × 5° source maps. Anthropogenic emissions are extracted, where available, from CAMS v6 for the year 2022 ([download link](https://eccad.sedoo.fr/#/data)). Data is filtered to remove the influence of agricultural soil which is included as part of the soil term. For NOx, aircraft emissions excluded from this term as are dealt with elsewhere in the model. Emissions not available from CAMS were taken from references as follows:

* Hydrogen - [Paulot, 2021](https://www.sciencedirect.com/science/article/pii/S0360319921001804)
* Acetaldehyde - [Millet, 2009](https://acp.copernicus.org/preprints/9/24225/2009/acpd-9-24225-2009.pdf)
* Butane - 'all butanes' in CAMS v6
* Methanol - 50% of total alcohol emissions in CAMS v6
* Acetone - [Fischer, 2012](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2011GL050086)
* A-pinene - 2:1 split of 'Monoterpenes' in CAMS v6 (A-pinene: B-pinene)
* B-pinene - 2:1 split of 'Monoterpenes' in CAMS v6 (A-pinene: B-pinene)
* Formic Acid - [Paulot, 2011](https://acp.copernicus.org/articles/11/1989/2011/acp-11-1989-2011.pdf)
* Acetic Acid - [Paulot, 2011](https://acp.copernicus.org/articles/11/1989/2011/acp-11-1989-2011.pdf)
* Ethanol - [Kirstine, 2012](https://acp.copernicus.org/articles/12/545/2012/acp-12-545-2012.pdf)
* MEK - GEOS-Chem
* Propionaldehyde - 1/3 of 'other aldehydes group' in CAMS v6
* T-butene - 'other alkenes' group in CAMS v6
* Methyl Brommide - [Saltzmann, 2022](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/2021JD035567)
* Emitted Organic Aerosol - 'OC' in CAMS v6

Biomass Burning emissions were taken from GFED4-0.25-2021 ([download link](https://eccad.sedoo.fr/#/data)) where available. Otherwise, emissions were taken as followed:

* Nitrogen Oxides - taken from GFED4-0.25-2018 as 2021 data not available
* Formaldehyde - taken from GFED4-0.25-2018 as 2021 data not available
* Butane - 'butanes and higher alkanes' from GFED4-0.25-2021 
* Propene - [Kaiser, 2012](https://bg.copernicus.org/articles/9/527/2012/bg-9-527-2012.pdf)
* Toluene - 'toluene-lumped' in GFED4-0.25-2021
* A-pinene - 2:1 split of 'Monoterpenes' in GFED4-0.25-2021 (A-pinene: B-pinene)
* B-pinene - 2:1 split of 'Monoterpenes' in GFED4-0.25-2021 (A-pinene: B-pinene)
* Formic Acid - [Paulot, 2011](https://acp.copernicus.org/articles/11/1989/2011/acp-11-1989-2011.pdf)
* Acetic Acid - [Paulot, 2011](https://acp.copernicus.org/articles/11/1989/2011/acp-11-1989-2011.pdf)
* MEK - 'other ketones' in GFED4-0.25-2021
* T-butene - 'butene and higher alkenes' group in GFED4-0.25-2021
* Methyl Bromide - [Andreae, 2019](https://acp.copernicus.org/articles/19/8523/2019/)
* Emitted Organic Aerosol - 'OC' in GFED4-0.25-2021

Vegetation emissions were taken from MEGAN where available. Methane, Ethane, Butane, Propane, Toluene and Methyl Bromide which were all take from CAMS-GLOB-BIO (2022)

Soil emissions were taken from EDGAR 2022 (anthro) where available ([download link](https://eccad.sedoo.fr/#/data)). For Hydrogen they were taken from [Paulot, 2021](https://www.sciencedirect.com/science/article/pii/S0360319921001804) and from [Paulot, 2011](https://acp.copernicus.org/articles/11/1989/2011/acp-11-1989-2011.pdf) for Formic and Acetic Acid 

Ocean emissions were taken from Oce-RETRO2000 where available ([download link](https://eccad.sedoo.fr/#/data)). Emissions not available from Oce-RETRO2000 were taken from references as follows:

* Methane - maximum of range given in [Weber, 2019](https://www.nature.com/articles/s41467-019-12541-7)
* Hydrogen - [Paulot, 2021](https://www.sciencedirect.com/science/article/pii/S0360319921001804) 
* Acetaldehyde - [Wang, 2019](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2019GL082034)
* Butane - 'butanes' in Oce-RETRO2000
* Methanol - [Bates, 2021](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2020JD033439)
* Isoprene - [Arnold, 2019](https://acp.copernicus.org/articles/9/1253/2009/)
* Dimethyl Sulphide - from CAMS-GLOB-OCE v4.1 (2022)
* Methyl Bromide - [Saltzmann, 2022](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/2021JD035567)
* Ammonia - [Sutton, 2013](https://royalsocietypublishing.org/rstb/article/368/1621/20130166/22181/Towards-a-climate-dependent-paradigm-of-ammonia)


<img width="1035" height="856" alt="Screenshot 2025-12-04 at 16 32 13" src="https://github.com/user-attachments/assets/985f34c9-0048-4ec0-8bb6-8216c7ebea70" />
Table 2: Surface Emissions utilised for Modern Day scenarios


A 'pre-industrial' emission scenario has also been developed. For this scenario, all anthropogenic emissions are assumed to be 0 and all soil, vegetation and ocean emissions are taken to be unchanged. Biomass burning emissions were taken from PI_ACCMIP where available and PI_FIREMIP where they were not. Emissions taken from FIREMIP were for Hydrogen, Acetaldehyde, Propene, Methanol, Acetone, A-pinene, B-pinene and MEK.

<img width="1015" height="847" alt="Screenshot 2025-12-04 at 16 32 49" src="https://github.com/user-attachments/assets/60acbd08-4839-4496-9d71-e3f68c31bcf3" />

Table 3: Surface Emissions utilised for Pre-Industrial scenarios

Because the model top is at ~100 hPa, stratospheric ozone production is parameterised by adding a net ozone flux across the upper boundary using fields from Li and Shine. No ozone loss flux to the stratosphere is included.

A stratospheric nitrogen-source term is also included, scaled to one-thousandth of the ozone flux. Three-dimensional emissions (e.g., aircraft, lightning) are also included.

### Deposition

Dry and wet deposition represent physical removal processes from the planetary boundary layer (PBL).

Dry deposition uses a resistance approach with species-dependent and position-dependent velocity. Deposition velocities at 50 m are calculated from velocities at 1 m and an aerodynamic velocity. If no parcels are present for a timestep, the flux is stored until parcels appear.

 <img width="326" height="138" alt="Screenshot 2025-12-04 at 14 45 56" src="https://github.com/user-attachments/assets/f96d505b-4b56-4bb9-8d72-96d3f35f7330" />

Wet deposition (for soluble species) depends on dynamic and convective precipitation. Convective precipitation (sub-grid) is modelled using a 30% fractional precipitation algorithm. STOCHEM removes species equally from each air parcel when precipitation occurs. Organic aerosols are also removed according to nitrate aerosol parameters.

### Diagnostics

Although STOCHEM is Lagrangian, outputs are mapped onto a 5° × 5° Eulerian grid. About two Lagrangian parcels occupy each Eulerian square on average, meaning mixed rural/urban/remote types are averaged together and may affect model–measurement comparisons.

Global burden is calculated by summing concentrations in all parcels. Reaction fluxes are generated by normalising by cell volume at the centre altitude.

Simulations used 1997/98 meteorological data, running for 24 months, with the first 12 months treated as spin-up.
***

***
