Here is a step-by-step guide to using `mdwf_db` to create a new ensemble in the database, and then begin the HMC.  Directory paths are specific to our Perlmutter project.  We will use
- a05m275: b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.0066/L40/T80

as an example.

- [Create a New DB Entry](#create-new-db-entry)
- [Compile Grid](#compile-grid)
- [Set up parameters for HMC](#set-hmc-params)
  * [Tepid start](#tepid)
  * [ReSeed start](#reseed)
- [Create input/batch and submit](#create-input-and-submit)

#### Create new DB entry

```
cd /global/cfs/cdirs/m2986/cosmon/mdwf
mdwf_db add-ensemble -s TUNING -d TUNING/b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.0066/L40/T80
```

#### Compile Grid
Ask Andre or Jamie


#### Set HMC Params
```
cd TUNING/b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.0066/L40/T80
```
First, it can be useful to set the path to the executable and binding script (`-e .` works if you are in the directory of your new ensemble).  The executable is almost unique to a given ensemble.  Even changing the volume can lead to optimizations where we change the hasenbusch masses or N_hasenbusch.  The binding scripts are less unique.  We should clarify with Jamie what subtle differences may arise.
```
mdwf_db update -e . -p "hmc_paths.exec_path=/global/cfs/cdirs/m2986/cosmon/mdwf/software/install_gpu/Grid_b4.333_b1.16Ls4_mc0.2714_ms0.023_ml0.0066_L40_T80/bin/Nf2p1p1"
mdwf_db update -e . -p "hmc_paths.bind_script_gpu=/global/cfs/cdirs/m2986/cosmon/mdwf/L48/bind.sh"
```
We can also specify many of the parameters needed to run the hmc that are used by the DB to make the input files and slurm scripts.  Some of the parameters will depend upon whether we are doing a new run (`mode=tepid`) or using a config from another ensemble to see it (`mode=reseed`) or continuing a run (`mode=continue`).

Lets start with parameters that are common on all cases.
- set information about the HMC
```
mdwf_db default_params set -e . --command hmc-script --variant gpu --input "trajL=4.0 lvl_sizes=11,1,1"
```
- set information about the batch job
```
 mdwf_db default_params set -e . --command hmc-script --variant gpu --job "mail_user=walkloud@lbl.gov nodes=8 ranks=32 mpi=2.2.2.4"
```




##### Tepid


##### Reseed
1. Copy lat and rng from nearby ensemble
2. Start with a few runs from a reseed run and get timing
3. Create chained jobs until cfg_max

###### Copy lat and rng from nearby ensemble
```
cp /global/cfs/cdirs/m2986/cosmon/mdwf/ENSEMBLES/b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.006/L40/T80/cnfg/ckpoint_EODWF_lat.1000 cnfg/
cp /global/cfs/cdirs/m2986/cosmon/mdwf/ENSEMBLES/b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.006/L40/T80/cnfg/RNG/ckpoint_EODWF_rng.1000  cnfg/
mv cnfg/ckpoint_EODWF_lat.1000 cnfg/ckpoint_EODWF_lat.0
mv cnfg/ckpoint_EODWF_rng.1000 cnfg/ckpoint_EODWF_rng.0
```
and create a README.txt to note the starting point.  `emacs cnfg/README.txt`
```
started from ens=b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.006/L40/T80 with cfg=1000 which had <q>~=0
set this starting config to cfg=0, and then start new chain from here
```
Now, let us set up a run for 3 configs starting with a reseed.  We don't know how long it will take, so let us pick a long time.
```
mdwf_db hmc-script gpu -e .  -i "config_start=0 n_trajec=15 mode=reseed" -j "time_limit=12:00:00 cfg_max=15" --update
```
Now we can create the input file and batch script.  In order to view the parameters we have specified, we can first do a dry run
```
mdwf_db hmc-script gpu -e . --dry-run
```
and when we are happy, we can do
```
mdwf_db hmc-script gpu -e . 
```
which should report making an input xml file as well as a slurm batch script.

#### Create Input and Submit