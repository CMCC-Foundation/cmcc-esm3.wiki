Welcome to the cmcc-esm3 wiki!

# [[Data Request]]


# Model Usage
### initial notes

After cloning the repo checkout submodules with 

```
./manage_externals/checkout_externals
```

# create pre-industrial case (atm ne30np4.pg3 , ocn tn1v4)

## concentration driven
./create_newcase -v --run-unsupported --case /users_home/cmcc/cmip01/cexp/B1850DEVLTbc.25 --compset 1850_CAM%DEV%LT%GHGMAM4_CLM51%BGC-CROP_CICE_NEMO%L75_HYDROS_SGLC_SWAV -res ne30pg3_n14 --machine cassandra

## emission driven
./create_newcase -v --run-unsupported --case /users_home/cmcc/cmip01/cexp/esm-spinup-piControl --compset 1850_CAM%DEV%LT%GHGMAM4_CLM51%BGC-CROP_CICE_NEMO%L75_HYDROS_SGLC_SWAV_BGC%BPRP -res ne30pg3_n14 --machine cassandra

**NOTE:** label **_BGC%B** activate 4 co2 tracers advected by the atmosphere (in cam namelist require co2_cycle=.true.)

# prepare case
./case_setup

# check run setting
```./preview_run```

# check namelist setting
```./preview_namelists```

Edit the following
- env_mach

# MODEL TUNING

## CAM

Describe change in parameters and the expected impact/changes on model output

## NEMO

Describe change in parameters and the expected impact/changes on model output
