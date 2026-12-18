# FVCOM-ICM v5.0

FVCOM-ICM v5.0 is a development of the FVCOM-ICM 4.0 model. The 4.0 release and its background are available from the [FVCOM-ICM project](https://github.com/ssmc-uw/FVCOM-ICM).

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

## Model configuration

The model reads [`WQM_welcome.nml`](WQM_welcome.nml) from the current working directory. Run the executable from the repository root so the namelist and its `inputs/...` paths resolve correctly.

The main options are grouped by namelist:

- `WQM_SETUP`: model version, variable counts, and switches for water quality, toxicant/tracer kinetics, zooplankton DVM (`ZOO_DVM`), and sediment dynamics (`SDM_KNT`).
- `TXC_SETUP`: toxicant input files, PCB or metal kinetics, bioaccumulation, and hotstart settings. The current configuration enables PCB kinetics and hotstart, and disables metal kinetics.
- `DVM_ZOOP`: swimming and layer parameters, read only when `ZOO_DVM = .TRUE.`. DVM is currently disabled.
- `SDM_SETUP`: suspended particulate matter and sediment parameters, read only when `SDM_KNT = .TRUE.`. Sediment dynamics is currently disabled. The input files named in this group are not included in `inputs/`; provide the case-specific files before enabling this option.

Edit the namelist for your case and ensure its referenced input files exist relative to the directory from which you run the model.

## Build

The build is configured in [`wqmsrc/makefile`](wqmsrc/makefile). It requires:

- A Fortran compiler with MPI support (the makefile uses `mpif90` by default).
- The NetCDF Fortran library.
- METIS for multiprocessor builds.

The makefile contains system-specific NetCDF paths and compiler flags; update these for your system before building. From the repository root:

```sh
make -C wqmsrc
```

The makefile currently names the executable `wqm_txc_v4`; this legacy name has not been changed in this source tree.

## Run

```sh
./wqmsrc/wqm_txc_v4
```

The executable is built in `wqmsrc/`; run it from the repository root so `WQM_welcome.nml` and the relative input paths are found.

Review `License_Disclaimer.pdf` and validate the model configuration and results for your application before use.
