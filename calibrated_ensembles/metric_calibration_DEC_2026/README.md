#  draw_ipcc_metric_reweighted_500_manifest.json

This calibration set was created using ciceroscm v2.1.5 (https://doi.org/10.5281/zenodo.25023630) and cscm-calibrate v1.0.0 (https://doi.org/10.5281/zenodo.25098398 ).

* `draw_metric_reweighted_500.json`
* `config.json`, `draw_metric_reweighted_500_manifest.json` and  `provenance.json` together define what is needed to reproduce the configuration using the archived version of the calibration workflow in cscm-calibrate.
* `draw_metric_reweighted_500_weights.npz` specifies the weights of the pruned ensemble from which the draw was made.



The calibration was done starting with a pre-step to create a prior based on Earth system model results for the energy balance model, followed by a step to prune the ensembles to members that reproduce historical warming reasonably well. Finally this calibration that was weighted with a 2026 updated set of historical targets and also with correlated metric targets for ECS, TCR and TCRE.
