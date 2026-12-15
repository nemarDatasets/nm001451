[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001451-blue)](https://doi.org/10.82901/nemar.nm001451)

# Ultra high-density 255-channel EEG-AAD dataset

## Overview
This BIDS `raw` electroencephalography (`EEG`) dataset contains all **120** 256-channel (`255` active Ag/Cl scalp/external EEG channels + `1` `Trigger` channel at `1,000 Hz`, `50 Hz` line frequency) recordings across all **30** normal-hearing male participants (`S0`–`S29`, ages `22–35`, **14.52 hours** total recording duration) from an auditory attention decoding (AAD) dichotic listening experiment at KU Leuven.

## Upstream Source Citation & Rights
- **Upstream Zenodo title**: Ultra high-density 255-channel EEG-AAD dataset
- **Upstream creators**: Mundanad Narayanan, Abhijith, Zink, Rob, Bertrand, Alexander
- **Pinned Zenodo deposit**: DOI `10.5281/zenodo.4518754`, Version `1.1.0` (https://zenodo.org/records/4518754; concept DOI `10.5281/zenodo.4518753`)
- **Primary publication**: Mundanad Narayanan, A., Zink, R., & Bertrand, A. (2021). *EEG miniaturization limits for stimulus decoding with EEG sensor networks*. Journal of Neural Engineering, 18, 056042. https://doi.org/10.1088/1741-2552/ac2629
- **License**: Creative Commons Attribution-NonCommercial 4.0 International (`CC-BY-NC-4.0`)

## What Was Converted vs. Omitted
- **Converted**: All **120** raw Compumedics Neuroscan Curry recordings (`S0_AAD_*`..`S29_AAD_*`, `.dat`/`.dap`/`.rs3`) across all **30** subjects converted into anonymized 24-bit `.bdf` files (with `StartYear`/`StartMonth`/`StartDay` Curry dates scrubbed to `Startdate X X X X` / `01.01.85`), `*_channels.tsv`, `*_eeg.json`, trigger-extracted `*_events.tsv`, `participants.tsv`, and regular-Git 4-file `derivatives/neuralreport/`.
- **Omitted**: `stimuli.zip` (Dutch audiobook `.wav` stimuli), `scripts.zip` (MATLAB helper scripts), `misc.zip` (layout JPEG / spherical loc table), and outer `.tar.gz`/Curry containers, all available at `https://zenodo.org/records/4518754`.

## Ethics Approval
Verbatim from Zenodo `10.5281/zenodo.4518754` description:
> "All of them signed an informed consent form approved by the KU Leuven ethical committee."
