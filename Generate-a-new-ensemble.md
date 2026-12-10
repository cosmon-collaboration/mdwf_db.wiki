Here is a step-by-step guide to using `mdwf_db` to create a new ensemble in the database, and then begin the HMC.  Directory paths are specific to our Perlmutter project.  We will use
- a05m275: b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.0066/L40/T80

as an example.

- [Conda ENV on Perlmutter](#conda-env)
- [Create a New DB Entry](#create-new-db-entry)
- [Compile Grid](#compile-grid)
- [Set up parameters for HMC](#set-hmc-params)
  * [Tepid start](#tepid)
  * [ReSeed start](#reseed)
- [Create input/batch and submit](#create-input-and-submit)

# Conda Env
You also need to start your python environment.  For that, we add the following to our `~/.bashrc` and `~/.condarc` files
```
#~/.condarc
envs_dirs:
  - /global/cfs/cdirs/m2986/cosmon/mdwf/scripts
```

```
#~/.bashrc
umask u=rwx,g=rwx,o=
module load conda
conda activate cosmon_mdwf
```
which will load `conda/Miniforge3-26.9.4-1` or whichever is latest they have.

Given this env, you should be able to from anywhere on Perlmutter, type
```
mdwf_db -h
```
and see the DB utils.  To get an overall status of all ensembles, run
```
mdwf_db status
```


# Create new DB entry
Go to the MDWF Root Directory on Perlmutter
```
cd /global/cfs/cdirs/m2986/cosmon/mdwf
```
Make sure the ensemble does not already exist.
```
mdwf_db status
```
IF `mdwf_db status` does not work for you - contact Andre.
Assuming it does, make sure the parameters of the action are not already listed.  The output of the above command will look something like
```
EID  NICK        beta   b     Ls  mc      ms      ml      L   T    N_CFG  C_therm  LAST_OP       LAST_USER  STATUS
---  ----------  -----  ----  --  ------  ------  ------  --  ---  -----  -------  ------------  ---------  ----------
19   a12m135     4.008  1.75  10  0.8555  0.0725  0.002   48  96   101    300      WIT_MRES      walkloud   PRODUCTION
...
13   a10m340     4.068  1.5   8   0.6608  0.056   0.013   20  40   149    100      WIT_MRES      walkloud   PRODUCTION
3    None        4.068  1.5   8   0.6608  0.056   0.016   20  40   21     ?        WIT_MESON2PT  walkloud   TUNING
```
where there might be a nickname (NICK) supplied or not for an ensemble.  The ensemble may be in PRODUCTION or TUNING stage.  TUNING implies something about the action parameters of HMC integration parameters are not yet fixed.  To be overly cautious, you can also look inside the `TUNING` and `ENSEMBLE` folders for the specific action you are thinking to make and verify the directory does not already exist.

When you are certain your parameters are new, we first create a new entry in the DB
```
mdwf_db add-ensemble -s TUNING -d TUNING/b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.0066/L40/T80
```
And now, we are ready to set parameters for the HMC run.


# Compile Grid
Ask Andre or Jamie


# Set HMC Params
To simplify using `mdwf_db` and store parameters in the DB we need to run jobs, we'll set these parameters.  I like to do so from the directory I am in, such that I can run `mdwf_db <COMMAND> -e .` versus using `mdwf_db <COMMAND> -e EID`, so my first step is to go to the ensemble directory.
```
cd TUNING/b4.333/b1.16Ls4/mc0.2714/ms0.023/ml0.0066/L40/T80
```
The first thing to do is set the exectuable and binding script for our specific ensemble.  The executable is nearly unique for each ensemble as action parameters are set a compile time.  The binding scripts are less unique.  Once you know the location of the executable and binding script, set them as
```
mdwf_db update -e . -p "hmc_paths.exec_path=/global/cfs/cdirs/m2986/cosmon/mdwf/software/install_gpu/Grid_b4.333_b1.16Ls4_mc0.2714_ms0.023_ml0.0066_L40_T80/bin/Nf2p1p1"
mdwf_db update -e . -p "hmc_paths.bind_script_gpu=/global/cfs/cdirs/m2986/cosmon/mdwf/L48/bind.sh"
```
Next, we set parameters that are common to all cases of generation (tepid, reseed, continue).  To see a list of all the `input` and `job` parameters you can set, run
```
mdwf_db hmc-script gpu --params
```
Now, lets set some information:
- set information about the HMC
```
mdwf_db default_params set -e . --command hmc-script --variant gpu --input "trajL=4.0 lvl_sizes=11,1,1"
```
- set information about the batch job
```
 mdwf_db default_params set -e . --command hmc-script --variant gpu --job "mail_user=walkloud@lbl.gov nodes=8 ranks=32 mpi=2.2.2.4"
```
Now, if we start from scratch, we'll do a TEPID start, otherwise, we'll copy a configuration from another ensemble with the same lattice volume and similar action parameters.  

### Tepid
A `mode=tepid` start is one that has small fluctuations away from a UNIT gauge field.  The small fluctuations help the solvers behave better than the strictly COLD start.  For a tepid start, we'll need to tell Grid not to do accept/reject steps until some starting trajectory, which can be roughly the length of 3 saves.  So, if the increment of the ensemble is 4, we'd start at 12, or if 5, then 15.  For the ensemble used in this example, we have a length of 5 between saved configs.
```
mdwf_db default_params set -e . --command hmc-script --variant gpu -i "mode=tepid n_trajec=15 NoMetropolisUntil=15" -j "time_limit=4:00:00"
```
I will then run this as described in [Create input/batch and submit](#create-input-and-submit), to make sure everything is working, and then I will update these default params and run again.
```
mdwf_db default_params set -e . --command hmc-script --variant gpu -i "mode=continue n_trajec=20" -j "time_limit=6:00:00 cfg_max=35"
```
where I make the time_limit a little longer than needed for 4 accept/reject steps.  Important things to note
- The scripts auto-detect and populate `config_start`
- I updated the `-i "mode=continue"` to continue the job, rather than start again
- I added `-j "cfg_max=35"` which will stop self-resubmissions after the largest saved config is `>= cfg_max`

Once you are comfortable things are running smooth, and you have a good idea what trajectory you want to generate up to, you can update again `cfg_max` and the HMC script will keep self-submitting itself until it reaches this point.

### Reseed

Whenever possible, we can begin with a seed configuration from another chain, which saves some thermalization time.  I find an ensemble with the same lattice volume and similar action parameters as a seed config.  I check the topological charge `<q>` of the configs and try and get one with `<q>~=0` if possible.  We then proceed in the steps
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
The `--update` at the end of the command will update the `default_params` set above.

###### Start with a few runs to get timing
Now we can create the input file and batch script.  In order to view the parameters we have specified, we can first do a dry run
```
mdwf_db hmc-script gpu -e . --dry-run
```
If the parameters need adjusting, follow the above example or instructions from `mdwf_db` to update, and when we are happy, we can do
```
mdwf_db hmc-script gpu -e . 
```
which should report making an input xml file as well as a slurm batch script.  Inspect the input xml file
```
less cnfg/HMCparameters.xml
```
and make sure they match what you specified.  Then inspect the slurm script
```
less cnfg/slurm/hmc_gpu_<CFG_START>_<CFG_END>.sh
```
and make sure all the SBATCH and srun and mpi parameters are what you want.  When happy, submit
```
sbatch cnfg/slurm/hmc_gpu_<CFG_START>_<CFG_END>.sh
```
You can optionally give it priority with `sbatch -q premium` if you want the first job to start sooner.


## For both TEPID and RESEED
Once you have a starting point after either method, and have runs near the thermalization point (so you know the time per saved config), set up the chained runs.  For these runs, you can start with a smaller number, and when comfortable, pick a number of trajectories to do that will take ~24 hours.  Then you can update the default parameters to generate the new self-submitting script that will go until cfg_max.  In my example, that is q
```
mdwf_db hmc-script gpu -e . -i "n_trajec=80" -j "time_limit=25:00:00 cfg_max=500" --update
```
MAKE SURE THAT `config_start` in the `cnfg/HMCparameters.xml` file matches the final config saved to disk.  



# Create Input and Submit
After you have updated all the parameters, you can inspect them via
```
mdwf_db hmc-script gpu -e . --dry-run
```
and then
```
mdwf_db hmc-script gpu -e .
```
which should create your input `cnfg/HMCparameters.xml` file and the slurm script.  Go ahead and submit.  It will keep self-submitting until it reaches `-j "cfg_max=$CFG_MAX"` - whatever you set that to.