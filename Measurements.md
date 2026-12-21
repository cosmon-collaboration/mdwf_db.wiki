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




# Mres


# Meson2pt


# Omega_sss
