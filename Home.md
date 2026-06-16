Welcome to the cmcc-esm3 wiki!


### initial notes

After cloning the repo checkout submodules with 

```
./manage_externals/checkout_externals
```

# create pre-industrial case (ocn tn1v3 L50)

./create_newcase -v --run-unsupported --case /users_home/cmcc/cmip01/cexp/B1850DEVLTbc.25 --compset 1850_CAM%DEV%LT%GHGMAM4_CLM51%BGC-CROP_CICE_NEMO%L75_HYDROS_SGLC_SWAV -res ne30pg3_n13 --machine cassandra

# prepare case
./case_setup

# check run setting
```./preview_run```

# check namelist setting
```./preview_namelists```

Edit the following
- env_mach

