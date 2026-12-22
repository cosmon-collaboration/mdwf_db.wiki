Here, we describe making the various measurements with `mdwf_db` utils.
Before moving beyond the `gauge_obs` measurements, make sure the ensemble is beyond the initial TUNING stage and ready.  Ie, you know what `C_therm` is by collecting the `gauge_obs`, and looking at $t_0$ and $w_0$ to decide `C_therm`.  The [mdwf_data_collection git repo](https://github.com/cosmon-collaboration/mdwf_data_collection) provides a utility `plot_gauge_obs.py` to help make this decision.

See instructions below for each measurement type.  Personally, my [Andre] preference is to `cd` into whatever ensemble I am working with and utilized the `-e .` option from `mdwf_db` to specify `this ensemble`.

- [Gauge Observables](#gauge-observables)
- [Mres](#mres)
- [Meson2pt](#meson2pt)
- [Omega_sss](#omega_sss)

# Gauge Observables
I will use `e=36` as an example.
```
cd /global/cfs/cdirs/m2986/cosmon/mdwf/TUNING/b4.238/b1.2Ls4/mc0.3599/ms0.0305/ml0.0088/L32/T64
mdwf_db wflow-script -e . -i "ALPHA1=0.01" -j "time_limit=2:00:00 nodes=1 mail_user=walkloud@lbl.gov job_name=t0_a06m375 config_start=0 config_end=1070 config_inc=5 nsim=4" --update
```
This will make an input file `t0/glu_smear.in` and batch script `t0/slurm/wflow_0_1070.sh`.  Inspect them.  When you are satisfied they are correct, submit the batch script `sbatch t0/slurm/wflow_0_1070.sh`.  On this ensemble, with a volume of $32^3\times64$, we should be able to run 4 flow measurements in parallel with GLU.

After the job completes successfully, you can collect the data.  If need be, re-create the scripts as above, choosing the first config that didn't finish as the config_start, or fixing other issues.  To collect the data
```
mdwf_db scan -e .
mdwf_db ingest gauge_obs -e .
mdwf_db status --measurements -e .
```
the last run verifies the DB has recorded the measurements.  We are now ready to collect the data in an HDF5 file
```
mdwf_db query gauge_obs -e 36 -o gauge_obs.h5
```
this can be done anywhere, for example if you want to collect gauge_obs from many ensembles in a single file.
You can now use `plot_gauge_obs.py` from [mdwf_data_collection git repo](https://github.com/cosmon-collaboration/mdwf_data_collection) to help determine C_therm.  This will help us determine if we need more configs in a given ensemble.  Before making that decision, if we're still tuning the parameters, we should compute the mesons to check we have the masses we want.




# Mres


# Meson2pt


# Omega_sss
The Omega baryon(s) are computed with Coulomb Gauge fixed wall sources following Jamie's paper [2404.02769](https://arxiv.org/abs/2404.02769), which found very precise $m_\Omega$ values this way.  In order to do the runs, we need
- coulomb gauge fixed configs
- chose the smearing iterations (depends on $\beta$ and minimally anything else)
- determine how many AMA solves to do (NT/2, NT/4?).

From Jamie, we have

$\beta$ | strange $(r/a)^2$ | charm $(r/a)^2$|
--------|-------------------|----------------|
4.008   | 25                | TBD            |
4.068   | 40                | TBD            |
4.160   | TBD               | TBD            |
4.238   | TBD               | TBD            |
4.333   | TBD               | TBD            |

### Coulomb gauge fixing
I will use `e=a12m375` as an example.  When deciding what `config_start` and `config_end` to chose, look at `meson2pt/DATA` to see what configs have been run and for now, stick with that range.
```
cd /global/cfs/cdirs/m2986/cosmon/mdwf/ENSEMBLES/b4.008/b1.75Ls10/mc0.8555/ms0.0725/ml0.0195/L16/T48
mdwf_db coulomb-script -e . -j "time_limit=2:00:00 nodes=1 mail_user=walkloud@lbl.gov job_name=coul_a12m375 config_start=148 config_end=620 nsim=8" --update
```
inspect the input file and batch script.  When you are happy, submit the batch script
```
sbatch cnfg_coul/slurm/coulomb_148_620.sh
```
When the `cnfg_coul` configs are generated, you can make the omega baryon measurements.  MAKE SURE YOU USE THE CORRECT `QuarkSmear` parameter from above.
```
mdwf_db omega-script -e . -i "Configurations.first=148 Configurations.last=620 Propagator_0.QuarkSmear=25,1,0 Propagator_1.QuarkSmear=25,1,0 AMA.NEXACT=2 AMA.NT=24" -j "mail_user=walkloud@lbl.gov job_name=omega_a12m375 account=ntnp" --update
```
When you are satisfied the input file and batch script are correct, submit the batch script.
When the job completes, ingest the data
```
mdwf_db scan -e .
mdwf_db ingest omega -e .
mdwf_db status --measurements -e .
```
When you are ready to collect and fit
```
mdwf_db query omega -e a12m375 -o <YOUR_OMEGA_FILE>.h5
```
