# Seismic Refraction Analysis

A Python-based, preliminary seismic refraction workflow for two shot gathers (Sources A and B). The project reads SEG-Y records, visualizes seismic sections, estimates first-arrival times, constructs travel-time curves, fits two linear branches, and evaluates simple horizontal- and dipping-interface interpretations.

## Project status

<sup>Academic analysis / exploratory geophysical interpretation</sup>

The interpretation is model-dependent and should not be treated as a unique subsurface solution.

## Repository contents

```text
.
├── data/
│   └── README.md
├── docs/
│   └── interpretation.md
├── notebooks/
│   └── Seismology_Analysis.ipynb
├── results/
│   └── .gitkeep
├── .gitignore
├── CITATION.cff
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── requirements.txt
└── SECURITY.md
```

## Analysis overview

1. Read the Source A and Source B seismic records from SEG-Y files with [ObsPy](https://obspy.org/).
2. Assign receiver offsets using the acquisition geometry assumed in the original analysis.
3. Display seismic sections and zoom into the first 0.25 seconds.
4. Pick first arrivals using a per-trace amplitude threshold equal to 5% of the maximum absolute amplitude.
5. Plot first-arrival time against offset, including interactive Plotly visualizations.
6. Fit two linear travel-time branches for each shot point.
7. Estimate upper-layer velocity, apparent refractor velocity, and second-branch intercept time.
8. Compare independent horizontal-interface depth estimates and calculate a preliminary dipping-interface model.

## Main numerical results

The accompanying analysis report documents the following branch-fit values:

| Parameter | Source A | Source B |
|---|---:|---:|
| First-branch velocity, V1 (m/s) | 1,058.91 | 1,095.56 |
| Second-branch apparent velocity, V2,app (m/s) | 2,583.26 | 4,406.16 |
| Second-branch intercept time, ti (s) | 0.0271 | 0.0424 |
| Horizontal-model depth (m) | 15.74 | 23.98 |

The notebook's two-layer dipping-interface calculation uses the values explicitly assigned in its final analysis cell. With those inputs, the calculation gives approximately:

| Parameter | Notebook calculation |
|---|---:|
| Mean upper-layer velocity (m/s) | 1,077.47 |
| Critical angle (degrees) | 19.40 |
| Interface dip (degrees) | 5.25 |
| Estimated true lower-layer velocity (m/s) | 3,243.34 |
| Depth below Source A (m) | 16.06 |
| Depth below Source B (m) | 23.56 |

**Numerical consistency note:** The report and notebook are not fully consistent. For example, the report lists a mean upper-layer velocity of 1,055.47 m/s, although the mean of its displayed Source A and Source B first-branch velocities is approximately 1,077.24 m/s. The notebook uses 1,059.38 m/s for Source A in its final calculation, while the report table lists 1,058.91 m/s. The notebook's formula also produces approximately 3,243.34 m/s for the lower-layer velocity and 16.06 m for the depth below A from its hard-coded inputs; these differ slightly from some values stated in the report. The repository documents these differences rather than silently reconciling them. Re-run the workflow with the original SEG-Y data and verify the picks and fitting windows before using the results.

## Input data

The notebook expects two SEG-Y files:

- `data/A.sgy` — Source A shot gather.
- `data/B.sgy` — Source B shot gather.

**The SEG-Y files are not included** because they were not provided with the notebook and report. See [`data/README.md`](data/README.md) for the expected placement and data-handling guidance.

## Installation

Python 3.10 is the recommended environment.

```bash
git clone https://github.com/<YOUR-USERNAME>/seismic-refraction-analysis.git
cd seismic-refraction-analysis

python -m venv .venv
```

Activate the environment:

**Windows (PowerShell)**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run the notebook

1. Copy `A.sgy` and `B.sgy` into the `data/` directory.
2. Start Jupyter:

   ```bash
   jupyter lab
   ```

3. Open `notebooks/Seismology_Analysis.ipynb`.
4. Run the cells from top to bottom.

The notebook saves the two static travel-time plots in `results/`. Plotly figures are displayed interactively inside the notebook.

## Methodological assumptions and limitations

- The subsurface is represented by a simplified two-layer model.
- Each layer is assumed to have an approximately constant seismic velocity.
- The first-arrival picker uses a fixed 5% per-trace amplitude threshold. This is sensitive to noise and trace amplitude characteristics.
- The Source A offset geometry is assigned as 3, 6, 9, ... m.
- The Source B geometry is assigned in reverse trace order, from 143 m to 2 m in 3 m increments.
- The travel-time fitting windows are selected manually (approximately 3-40 m and 45-120 m).
- Two shot points and a simple model do not uniquely establish interface geometry.
- The inferred dip direction depends on the adopted acquisition orientation and sign convention.

These results are for educational and exploratory purposes. Validate acquisition geometry, first-break picks, and model assumptions before drawing geological or engineering conclusions.

## Tools and libraries

- Python
- [ObsPy](https://obspy.org/) — seismic data handling and visualization
- [NumPy](https://numpy.org/) — numerical computation
- [SciPy](https://scipy.org/) — linear regression
- [Matplotlib](https://matplotlib.org/) — static plots
- [Plotly](https://plotly.com/python/) — interactive plots
- [Jupyter](https://jupyter.org/) — notebook environment

## License

This project is distributed under the MIT License. See [`LICENSE`](LICENSE). The license applies to the repository's original code and documentation; it does not grant rights to third-party or field data that may be added later.

## Citation

If you use this project in academic work, please cite it using the metadata in [`CITATION.cff`](CITATION.cff). Replace the placeholder repository URL and author details if you fork or publish it under a different account.

## Contributing

Suggestions, bug reports, and improvements are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting a pull request.
