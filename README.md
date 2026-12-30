
# Older and newer items in community repair data

R code that compares how often older and newer items are repaired successfully at community repair events.

## Data

Open Repair Alliance, aggregate data set, October 2026 release, [github.com/openrepair/data](https://github.com/openrepair/data), licence CC BY-SA 4.0. The script downloads the two data files (about 116 MB) and keeps a copy, so they are downloaded only once.

## How to run

1. Open the R script and write the path of a folder on your computer under "Set your own folder here". The folder must already exist.
2. Run the whole script. It takes about 25 to 45 minutes. Finished steps are skipped if you run it again.

The results were produced with R 4.5.2. The packages `data.table`, `ggplot2` and `ragg` are installed if they are missing.

## Steps

| Step | What it does |
|---|---|
| 00 | Coverage of the data, main comparison of older and newer items, comparison by product |
| 01 | Production periods, repair outcomes, reasons for failure |
| 02 | Sample, product mix, robustness checks |
| 03 | Parts of the raw difference, organisations and countries, age bands |
| 04 | Age limits from 5 to 40 years, failures without a recorded reason |
| 05 | Checks of the 20-year limit, recording of the production year, logistic model |
| 06 | Groups that record the year for most items, comparison within the same repair group |
| Figures | Draws all figures in PDF, Tiff and PNG format |
