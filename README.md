# ciceroscm-calibrated-configuration-sets

Data repository for ciceroscm calibrated configuration sets and calibrated ensembles

This calibration set includes two calibrated ensembles in the `calibrated_ensembles` directory

Both of these were calibrated to with `ciceroscm` v.2.1.5 https://doi.org/10.5281/zenodo.25023630 and calibrate with v1.0.0 of `cscm-calibrate` https://doi.org/10.5281/zenodo.25098398 

Two calibration versions are included in one subfolder each. Both include a pre-step to create a prior based on Earth system model results for the energy balance model, followed by a step to prune the ensembles to members that reproduce historical warming reasonably well. After that the two calibrations diverge:

* `RCMIP_III_DEC_2026` includes a calibration based on the RCMIP III protocol targets that are used to produce a reweighted ensemble set from which 500 members have been drawn. The reweighting does not include the RCMIP land carbon sink target, as satisfying both ocean and land carbon sinks simultaneously proved infeasible.

* `metric_calibration_DEC_2026` includes a calibration that was weighted with a slightly updated set of hisotrical targets and also with correlated metric targets for ECS, TCR and TCRE.

In the folders the files that end in `_500.json` are the runnable calibration sets. The files that end in `manifest.json` have run manifest for reproducibility. All inputs and details should then be reproducibile from the correct version of `cscm-calibrate` at least as long as all inputs are available, in which case their provenance can be checked.
