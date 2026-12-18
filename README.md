# FVCOM-ICM 5.0

FVCOM-ICM 5.0 is a development of the FVCOM-ICM 4.0 model. The 4.0 release and its background are available from the [FVCOM-ICM project](https://github.com/ssmc-uw/FVCOM-ICM).

FVCOM-ICM originated at the University of Massachusetts with support from the U.S. Army Corps of Engineers. Pacific Northwest National Laboratory (PNNL) subsequently developed and applied the model for water-quality studies in Puget Sound, the Georgia Basin, and the Strait of Juan de Fuca (Salish Sea).

## Changes since 4.0

- Adds optional diel vertical migration (DVM) for small and large zooplankton. Enable it with `ZOO_DVM` in `WQM_SETUP` and provide its parameters in the `DVM_ZOOP` namelist.
- Adds an optional sediment-dynamics pathway controlled by `SDM_KNT`, with related updates to sediment, suspended particulate matter, and toxicant handling.
- Includes updates to toxicant input/output and restart handling, plus fixes to numerical and restart edge cases.

## Repository layout

- `wqmsrc/`: Fortran model source and build configuration.
- `inputs/`: example and case-specific model input files.
- `METIS_source/`: METIS source and library used for multiprocessor builds.
- `WQM_welcome.nml`: model configuration/namelist file.
- `License_Disclaimer.pdf`: license and disclaimer information.

## Build

The build is configured in [`wqmsrc/makefile`](wqmsrc/makefile). It requires:

- A Fortran compiler with MPI support (the makefile uses `mpif90` by default).
- The NetCDF Fortran library.
- METIS for multiprocessor builds.

The makefile contains system-specific NetCDF paths and compiler flags; update these for your system before building. From the repository root:

```sh
cd wqmsrc
make clean
make
```

The makefile currently names the executable `wqm_txc_v4`; this legacy name has not been changed in this source tree.

## Run

Run the executable with the working directory, namelist, and input files set up for your model case. For example:

```sh
cd wqmsrc
./wqm_txc_v4
```

Consult the namelist and input files for the options available in your configuration. In particular, DVM parameters are read from `DVM_ZOOP` when `ZOO_DVM` is enabled.

Review `License_Disclaimer.pdf` and validate the model configuration and results for your application before use.
