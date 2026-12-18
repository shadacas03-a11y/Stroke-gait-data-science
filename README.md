# Neuromuscular coordination and gait asymmetry after stroke

Data science project, MSc Complex Systems Engineering, Centrale Méditerranée (2026–2027).
Author: Sharon Daniela Castro Blanco

## Research question

In people after stroke, how do the paretic and non-paretic legs differ in joint range of motion (ROM) and in mean normalised muscle activation during walking, and is the size of the muscle asymmetry associated with the size of the ROM asymmetry?

## Main findings

- Knee and hip ROM were larger on the paretic side (knee +10.0°, hip +7.0°); ankle and pelvis did not differ.
- Only the gastrocnemius showed a significant difference in mean normalised EMG after Holm correction (lower on the paretic side).
- No association between muscle asymmetry and ROM asymmetry survived correction.

## Data

Van Criekinge, T., et al. (2023). *A full-body motion capture gait dataset of 138 able-bodied adults across the life span and 50 stroke survivors.* Scientific Data, 10, 852.

- Article: https://doi.org/10.1038/s41597-023-02767-y
- Data repository: https://springernature.figshare.com/collections/A_full-body_motion_capture_gait_dataset_of_138_able-bodied_adults_across_the_life_span_and_50_stroke_survivors/6503791/1
- Files used (unmodified, in `data/raw/`):
  - `MAT_normalizedData_PostStrokeAdults_v27-02-23.xlsx` (analysed)
  - `MAT_normalizedData_AbleBodiedAdults_v06-03-23.xlsx` (inspected, not analysed)
  - `supplementary_tables_41597_2023_2767_MOESM1_ESM.pdf`

The data may be shared and reused provided the original article is cited. The original files are included in this repository and have not been edited.

## How to run

This project uses [uv](https://docs.astral.sh/uv/). It requires Python 3.14 (uv will download it if needed).

```bash
git clone https://github.com/shadacas03-a11y/Stroke-gait-data-science.git
cd Stroke-gait-data-science
uv sync
uv run jupyter lab
```

Open `notebooks/stroke_gait_analysis.ipynb` and run Kernel > Restart Kernel and Run All Cells.

## Project structure
data/raw/ original data files (unmodified)
figures/ images used in the notebook
notebooks/ stroke_gait_analysis.ipynb (the analysis)
pyproject.toml project definition and dependencies
uv.lock resolved dependency versions

## Repository

https://github.com/shadacas03-a11y/Stroke-gait-data-science