# fungal-biomethane-simulation-framework

**Fungal Pretreatment-Assisted Biomethane Simulation**

This repository contains the final Python simulation script used for the manuscript:

**Fungal Pretreatment-Assisted Biomethane Production from Food Waste: A Model-Ready Review and Simulation Framework**

The model is a literature-informed computational framework for screening biomethane production from food waste with fungal pretreatment and spent coffee grounds (SCG) as a co-substrate. It does not use new laboratory measurements. Instead, it uses published parameter ranges and fixed model assumptions to compare scenario behaviour and identify candidate operating conditions for future experimental validation.

---

## Purpose of the Model

The simulation was developed to connect fungal pretreatment conditions with anaerobic digestion performance. The model follows this pathway:

**Food-waste composition → SCG mixing → fungal pretreatment → solubilisation and hydrolysis → methane production → raw biogas CH₄ fraction → energy recovery → risk/stability score → scenario comparison**

The model is intended for:

* literature-informed scenario screening;
* comparing fungal pretreatment intensity levels;
* testing SCG co-substrate screening/stress scenarios;
* showing the effect of high organic loading rate (OLR) on risk-adjusted methane output;
* generating reproducible tables and figures for the manuscript.

The model is **not intended to be treated as an experimentally validated anaerobic digestion model at this stage**.

---

## Main Script

The main simulation file is:

```text
Final_Biomethane_Simulation_Short_XAxis.py
```

This script runs the full S1–S9 simulation, generates the scenario summary table, saves CSV outputs, and plots all figures with shortened x-axis labels.

---

## Software and Packages

The script was prepared for **Google Colab** and uses standard scientific Python packages:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from IPython.display import display, Markdown
```

Before final manuscript submission, the exact runtime versions can be recorded from Google Colab using:

```python
import sys
import numpy as np
import pandas as pd
import matplotlib

print("Python:", sys.version)
print("NumPy:", np.__version__)
print("Pandas:", pd.__version__)
print("Matplotlib:", matplotlib.__version__)
```

Suggested manuscript wording after recording the versions:

> The simulation was implemented in Python using Google Colab. Numerical calculations, data handling, and plotting were performed using NumPy, Pandas, and Matplotlib, respectively. The final script and scenario-output files are available in the GitHub repository associated with this manuscript.

---

## Model Basis

The simulation uses a fixed **10 kg wet-mass batch basis** with:

* total solids fraction = **0.25**;
* volatile-solids fraction of TS = **0.90**;
* total VS basis = **2.25 kg VS**.

Food waste and SCG are represented through carbohydrate, protein, lipid, and inert fractions.

Methane potential is calculated using literature-derived biochemical methane potential coefficients:

| Organic fraction |     BMP coefficient |
| ---------------- | ------------------: |
| Carbohydrate     | 0.415 Nm³ CH₄/kg VS |
| Protein          | 0.496 Nm³ CH₄/kg VS |
| Lipid            | 1.014 Nm³ CH₄/kg VS |
| Inert fraction   |     0 Nm³ CH₄/kg VS |

Fungal pretreatment is represented through a **fungal pretreatment severity index (FPSI)**. The FPSI is a heuristic model layer that combines enzyme dose, pretreatment time, temperature, and pH responses. It is used to modify substrate solubilisation, hydrolysis rate, lag phase, and treated biodegradability.

---

## Scenario Definitions

The final simulation contains nine scenarios:

| Scenario | Description                                    |
| -------- | ---------------------------------------------- |
| S1       | Control: food waste only, no pretreatment      |
| S2       | Low fungal pretreatment                        |
| S3       | Moderate fungal pretreatment                   |
| S4       | High fungal pretreatment                       |
| S5       | Long/extended pretreatment                     |
| S6       | Moderate pretreatment + 10% SCG                |
| S7       | Moderate pretreatment + 20% SCG                |
| S8       | Moderate pretreatment + 30% SCG                |
| S9       | Moderate pretreatment + 10% SCG under high OLR |

The SCG scenarios are treated as **screening/stress scenarios**, not as confirmed optimum SCG ratios.

---

## Outputs Generated

Running the script generates the following CSV files:

```text
scenario_summary_results.csv
methane_time_series_results.csv
```

The script also generates figures for:

* methane yield across scenarios;
* methane improvement from fungal pretreatment;
* methane energy recovery;
* predicted CH₄ fraction in raw biogas;
* cumulative methane production using the modified Gompertz equation;
* risk and stability indicators;
* FPSI × OLR optimisation heatmap;
* sensitivity ranking.

---

## Methane-Improvement Calculation

The methane-improvement percentage in the script is calculated internally for each scenario using the scenario’s own untreated biochemical methane value as the comparator:

```text
Improvement (%) = (CH4_treated_m3 - CH4_control_m3) / CH4_control_m3 × 100
```

For **S1**, no pretreatment is applied, so the improvement is **0%**.

For **S2–S5**, the value shows the biochemical improvement due to fungal pretreatment for food waste.

For **S6–S9**, the value shows the improvement relative to the matched mixed-substrate control for the same SCG-containing feed composition, not relative to the S1 food-waste-only baseline.

Suggested figure-caption wording:

> Methane-improvement values represent biochemical methane improvement calculated against the untreated control condition for the same substrate composition in each scenario. Therefore, SCG-containing scenarios are compared with their matched untreated mixed-substrate baseline rather than with the S1 food-waste-only baseline.

---

## High-OLR Interpretation

The model distinguishes biochemical methane production from practical risk-adjusted methane output.

High OLR does not directly reduce the biochemical methane potential of the substrate. Instead, high OLR increases the OLR risk term, reduces the stability score, and therefore lowers the practical methane output after stability adjustment.

This distinction is important because the substrate may still contain methane potential, but aggressive loading can make the recoverable methane lower under the model’s risk-adjusted framework.

---

## Energy Calculation

Methane energy is calculated from practical methane volume using the lower heating value of methane:

```text
E_CH4 = V_CH4 × 35.8 MJ/m³
```

The result is converted to kWh using:

```text
E_CH4(kWh) = E_CH4(MJ) / 3.6
```

Electricity potential is estimated using an assumed CHP efficiency of **0.35**.

These values represent **gross methane energy**, not net energy, because pretreatment, aeration, mixing, heating, and upgrading energy demands are not included in the current model.

---

## Reproducibility Note

All tables and figures should be generated from the same final Python run to avoid inconsistencies between the manuscript table, exported figures, and interpretation.

The shortened **S1–S9** x-axis labels in the figures are only a presentation change and do not alter the scenarios, calculations, or results.

---

## Citation, Use, and License

Copyright © 2026 Mohammad Imamul Hossain. All rights reserved.

This repository is provided for manuscript review and research documentation only.

No permission is granted to copy, modify, distribute, or reuse the code without written permission from the author.

No open-source license is granted for this repository.
