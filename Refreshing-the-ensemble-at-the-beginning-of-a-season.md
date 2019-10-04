This page documents the steps for refreshing the ensemble at the beginning of a new season.

1. Update [the participation guidelines](https://github.com/FluSightNetwork/cdc-flusight-ensemble/blob/master/guidelines.md), as appropriate.
1. By reaching out to teams, establish a working sense of what models will be submitted.
1. Before making any changes to the repository, create a tagged version and/or branch marking files that represent the end of the last season. This makes it easy to switch back to files as they were at a certain point in time.
1. For models that were used last season and will be used again use [`./scripts/move-last-years-files.R`](https://github.com/FluSightNetwork/cdc-flusight-ensemble/blob/master/scripts/move-last-years-files.R) to migrate files from the `./model-forecasts/real-time-component-models` to the `./model-forecasts/component-models` directory.
1. Make sure that the current national and regional-level [ILI baseline data published by CDC](https://www.cdc.gov/flu/weekly/overview.htm) has been entered into [the file maintained by the CDC on GitHub](https://github.com/cdcepi/FluSight-forecasts/blob/master/wILI_Baseline.csv). 
1. Update the "ground truth" data in the `./scores/target-multivals.csv` file by running `./scripts/calculate-targets.R`.
1. Recalculate all scores for component models in the `master` branch using `./scripts/generate-scores.js`. See [[Code Documentation]] for more details.
1. Establish a list of ensemble models to test for the given season. Ideally, write this down on GitHub somewhere, so we have a time-stamp of the "data analysis plan", including the method we will use to choose an ensemble.
1. Generate leave-one-season-out cross-validation forecasts for all ensemble models using this the set of ensemble models defined above.
1. Re-generate scores (see step above) so that the updated ensemble forecasts are now scored as well.
1. Summarize scores and pick one ensemble to submit.
1. Confirm that ensemble weights for all ensemble specifications are saved and stored in GitHub.
1. Wait for the season to start and once it does, use the [[Creating ensemble submission]] guidelines to create weekly submissions.
