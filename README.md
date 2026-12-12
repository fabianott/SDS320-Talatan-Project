# Talatan Solar Park: Mapping and Growth from Sentinel-2, 2016 to 2026

Semester project for SDS320 (Spatial Data Analytics), University of Zurich. Author: Fabian Ott.

## Short summary

The Talatan solar park in Qinghai, China, is one of the largest photovoltaic (PV) installations in the world. A U-Net trained on seven hand-labelled Sentinel-2 scenes from 2020 maps its PV area for every year from 2016 to 2026. On an independent hand-labelled scene from 2026 it reaches an IoU of 0.95, and 0.93 on a second park (Golmud) that it never saw. The mapped PV area grew more than fivefold, from about 66 km² in 2016 to about 349 km² in 2026.

## Research question

How much did the PV area of the Talatan solar park grow between 2016 and 2026, and how reliably can it be mapped from Sentinel-2 with a segmentation model trained on a single year?

## Data sources

- **Sentinel-2 Level-2A**, bands B02, B03, B04, B08 (10 m) and B11, B12 (20 m, resampled to 10 m), from the Microsoft Planetary Computer (STAC API, no account needed). Downloaded by the notebooks, not stored in the repository.
- **Hand labels** of the PV area, digitised in QGIS: seven dates in 2020 for training, 2026-10-06 for testing and 2026-11-06 for the Golmud transfer test. Stored in `data/raw/vectors/`.

Coverage, CRS, licences and processing steps are documented in [`data/README.md`](data/README.md).

## Methods

1. **Scene selection.** Clouds and snow are screened over the park itself with the Scene Classification Layer. For the time series, the clearest scene between mid-August and the end of October is taken for each year. For 2016, 2022, 2025 and 2026 a nearby day was chosen by visual inspection instead (see notebook 05).
2. **Preprocessing.** Offset correction for processing baseline 04.00, scaling to 8 bit with one upper limit per band, and tiling into 384 × 384 px tiles.
3. **Model.** U-Net with a ResNet34 encoder (`geoai`), trained for 50 epochs on six bands. The two shortwave infrared bands separate the dark modules from bright, dry soil.
4. **Evaluation.** IoU, F1, precision and recall on the 2026 test scene, also separately for plants built before and after 2020, and on the Golmud solar park without retraining.
5. **Application.** PV area for each year from 2016 to 2026, and a visual check on four further parks in India, Germany and Spain.

## Repository structure

```
├── README.md
├── LICENSE
├── environment.yml               Python environment
├── run_all.sh                    runs all notebooks in order
├── data/
│   ├── README.md                 data documentation
│   └── raw/vectors/              hand labels (other data folders are not tracked)
├── notebooks/
│   ├── 01_data_search.ipynb          scene search and download
│   ├── 02_labels_and_tiles.ipynb     label repair, scaling, tiling
│   ├── 03_train_model.ipynb          U-Net training
│   ├── 04_predict_and_evaluate.ipynb prediction and evaluation 2026
│   ├── 05_time_series.ipynb          time series 2016 to 2026
│   ├── 06_golmud_transfer.ipynb      transfer test on the Golmud solar park
│   └── 07_transfer_sites.ipynb       four further parks, visual check
├── scripts/
│   ├── scene_search.py           STAC search and download
│   └── preprocessing.py          scaling to 8 bit, one limit per band
└── results/
    ├── figures/                  maps and figures
    └── evaluation/               metrics and areas as CSV
```

## How to run

```bash
git clone https://github.com/fabianott/SDS320-Talatan-Project.git
cd SDS320-Talatan-Project
conda env create -f environment.yml
conda activate sds320-talatan
./run_all.sh
```

`run_all.sh` runs the notebooks 01 to 07 in order; they can also be run one by one in that order. Notebook 04 must run before 06, which compares its result with the Talatan metrics. A full run takes about two hours on a laptop, most of it the training in notebook 03.

## Results

| Test | IoU | F1 | Precision | Recall | Mapped / labelled area |
| --- | --- | --- | --- | --- | --- |
| Talatan, 2026-10-06, whole scene | 0.95 | 0.97 | 0.96 | 0.98 | 346.5 / 338.8 km² |
| Talatan, only plants built after 2020 (unseen) | 0.93 | 0.96 | | | |
| Golmud, 2026-11-06 (transfer, no retraining) | 0.93 | 0.96 | 0.97 | 0.95 | 63.3 / 64.7 km² |

On Talatan, most errors are false positives along block edges and the tracks between blocks, so the model maps about 2 % more area than labelled. On Golmud, most of the error is missed area in older plants with bright modules; with a 10 km margin around the park the IoU stays at 0.92.

![PV area of the Talatan solar park per year](results/figures/area_time_series.png)

| Year | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PV area (km²) | 66.4 | 71.1 | 92.5 | 95.9 | 129.6 | 160.7 | 167.0 | 232.2 | 306.2 | 340.7 | 349.2 |

Growth was strongest in 2023 and 2024 (about 65 and 74 km² per year) and almost paused in 2021/22 and 2025/26. Scene dates are listed in [`area_time_series.csv`](results/evaluation/area_time_series.csv). The control points in that table compare the yearly scene with a hand label of a different day (2020-08-20 against the labels of 2020-12-23, 2026-10-03 against 2026-10-06). The park grew between August and December 2020, so the 2020 difference of −15 km² is mostly construction in those four months, not model error.

Further figures: [error map 2026](results/figures/evaluation_2026-10-06.png), [growth map](results/figures/growth_map.png), [maps per year](results/figures/maps_per_year.png), [animation](results/figures/growth_animation.gif), [probability map 2026](results/figures/probability_2026-10-06.png), [Golmud error map](results/figures/evaluation_golmud_2026-11-06.png), [Golmud with 10 km margin](results/figures/evaluation_golmud_large_2026-11-06.png). On the four further parks ([Khavda](results/figures/prediction_khavda_2026-10-04.png), [Witznitz](results/figures/prediction_witznitz_2026-08-15.png), [Francisco Pizarro](results/figures/prediction_pizarro_2026-10-14.png), [Núñez de Balboa](results/figures/prediction_balboa_2026-10-27.png)) the modules are found everywhere, including the Spanish tracker plants ([overview](results/figures/transfer_sites_overview.png)). Areas are in [`area_transfer_sites.csv`](results/evaluation/area_transfer_sites.csv).

## Limitations

- The model was trained on one park and one year. Transfer was measured on one other park (Golmud) in a similar setting; the four further parks were only checked visually.
- The model partly includes block edges and the tracks between blocks, so absolute areas are about 2 to 3 % too high. Year-to-year differences of a few km² are not meaningful; only the trend is.
- The test scene is independent in time but not fully in space: 43 % of its labelled area lies on plants already seen in training. The validation IoU (0.98) is optimistic for the same reason.
- For three years (2022, 2025, 2026) the automatically chosen scene was replaced after the model missed parts of the park on it. This choice depends on the model output and may make the time series smoother than it would be with a fixed rule.
- All figures come from a single training run. The hand labels were drawn on the same 10 m imagery and are themselves uncertain at block edges.

## AI use

Claude (Anthropic) was used as an assistant for structuring and debugging the code and for restructuring and improving the wording of the documentation. The content, including the study design, scene selection, all labels, model configuration and the interpretation of the results, is the author's own, and all code and text were reviewed and revised by the author.

## Licence and citation

Code: MIT licence (see [`LICENSE`](LICENSE)). Hand labels: CC BY 4.0. Sentinel-2 data: Copernicus data policy, "Contains modified Copernicus Sentinel data 2016 to 2026".

> Ott, F. (2026). Mapping the growth of the Talatan solar park from Sentinel-2 imagery using semantic segmentation. SDS320 semester project, University of Zurich. https://github.com/fabianott/SDS320-Talatan-Project
