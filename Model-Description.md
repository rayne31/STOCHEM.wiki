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

A table of A values for the 9 output levels and corresponding pressures/heights is used (from Cooke et al.).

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

Surface emissions (from oceans, soil, anthropogenic sources, biomass burning) are distributed using 5° × 5° source maps. Many emissions derive from the 1998 POET inventory.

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
