<h1 align="center">Reject ICA Components from Epoched MEG/EEG Data</h1>

<p align="center">
  Removes ICA components from epoched MEG/EEG data with MNE-Python ICA.apply, using manually listed and/or automatically detected EOG and ECG components.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.764"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.764-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Removes ICA components from epoched MEG/EEG data with MNE-Python ICA.apply, using manually listed and/or automatically detected EOG and ECG components.**

Reads epochs and a fitted ICA solution (e.g. from an ICA-fit App), builds the list of components to remove from the indices in `exclude` and, optionally, the components flagged by `ICA.find_bads_eog` and `ICA.find_bads_ecg`, then reconstructs the epochs without them with `ICA.apply`. It also writes an overlay figure comparing the average before and after removal, an HTML QC report and a `product.json` summarizing the exclusions. Use it after fitting ICA to clean ocular and cardiac artifacts from epoched data; the ICA solution must have been fitted on data with matching channels.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/epochs` · `neuro/meeg/mne/ica` |
| **Outputs** | `neuro/meeg/mne/epochs` (tag `ica_applied`) · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 16 GB memory · 0.5 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.764](https://doi.org/10.25663/brainlife.app.764) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `epo` | `neuro/meeg/mne/epochs` | yes | Epoched MEG/EEG data to clean. |
| `ica` | `neuro/meeg/mne/ica` | yes | Fitted ICA decomposition (e.g. from an ICA-fit App). |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/epochs` (tag `ica_applied`) | The corrected epochs (`meg-epo.fif`). |
| `out_figs` | `generic/image/png` | `plot_overlay.png`, the ICA overlay comparing the average before and after removing the components. |
| `out_report` | `report/html` | HTML QC report of the ICA decomposition (`report.html`). |

<details>
<summary><b>Parameters</b> (5)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `exclude` | string | `""` | Indices of the ICA components to remove, separated by commas or spaces (e.g. `0, 3`). Blank: no component is listed manually. |
| `reject_EOG` | boolean | `false` | Detect and remove EOG-related components with `mne.preprocessing.ICA.find_bads_eog`. |
| `EOG_chan` | string | `""` | Name of the EOG channel used for the EOG detection; a channel number does not select a channel (the detection is skipped with a warning). Blank lets MNE choose the channel. |
| `reject_ECG` | boolean | `false` | Detect and remove ECG-related components with `mne.preprocessing.ICA.find_bads_ecg`. |
| `ECG_chan` | string | `""` | Name of the ECG channel used for the ECG detection; a channel number does not select a channel (the detection is skipped with a warning). Blank lets MNE choose the channel. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.764](https://doi.org/10.25663/brainlife.app.764), choose the epochs (`epo`) and the fitted ICA decomposition (`ica`) from your project, set the parameters and press **Execute**. The corrected epochs (`meg-epo.fif`), the overlay figure and the HTML report are saved to your project.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository with its submodules:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/ICA-apply-epo.git
   cd ICA-apply-epo
   ```

2. Create `config.json` with the paths to your inputs and the parameters:

   ```json
   {
       "epo": "/path/to/sub-01_task-example_epo.fif",
       "ica": "/path/to/sub-01_task-example_ica.fif",
       "exclude": "",
       "reject_EOG": false,
       "reject_ECG": false,
       "EOG_chan": "",
       "ECG_chan": ""
   }
   ```

3. Run `./main`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `exclude` | string | `""` | Indices of the ICA components to remove, separated by commas or spaces. The `exclude` list stored in the ICA file is not used: it is replaced by this list, to which any automatically detected components are added. Blank (or `None`): no component is listed manually. |
| `reject_EOG` | boolean | `false` | Whether to automatically detect and remove EOG-related components using `mne.preprocessing.ICA.find_bads_eog`. |
| `EOG_chan` | string | `""` | Name of the EOG channel used for the detection. A channel number does not select a channel: MNE rejects it, so the detection is skipped with a warning in `product.json`. Blank: `None` is passed to MNE, which chooses the channel. |
| `reject_ECG` | boolean | `false` | Whether to automatically detect and remove ECG-related components using `mne.preprocessing.ICA.find_bads_ecg`. |
| `ECG_chan` | string | `""` | Name of the ECG channel used for the detection. A channel number does not select a channel: MNE rejects it, so the detection is skipped with a warning in `product.json`. Blank: `None` is passed to MNE, which chooses the channel. |

## Local Testing

```bash
# Edit config.json to point "epo" and "ica" at real files, then:
python main.py
```

## Technical Details

The app uses MNE-Python's ICA functionality to apply component exclusion to epoched data. It supports:
- Manual component exclusion via index specification
- Automatic EOG artifact detection using correlation analysis (`ICA.find_bads_eog`, z-score threshold 3.0 on the EOG channel band-passed at 1-10 Hz)
- Automatic ECG artifact detection using cross-trial phase statistics (`ICA.find_bads_ecg`, `method='ctps'`, automatic threshold, ECG channel band-passed at 8-16 Hz)
- Quality control visualization and reporting

The detection thresholds and frequency bands are fixed in `main.py`; they are not configuration parameters. If an automatic detection fails (for example because no suitable channel is found), a warning is written to `product.json` and the app continues with the components already selected.

## Limitations

- The components removed are those in `exclude` plus the automatically detected ones; components already marked in the ICA file itself are not applied unless they are repeated in `exclude`.
- The ICA decomposition must have been fitted on data whose channels match the epochs.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Reject ICA Components from Epoched MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.764](https://doi.org/10.25663/brainlife.app.764)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Saeed Zahran (https://github.com/zahransa)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
