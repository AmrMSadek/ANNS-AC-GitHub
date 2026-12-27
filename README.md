# ANNS-AC — Air Conditioner Performance Prediction System

A MATLAB App Designer application for comparing laboratory air-conditioner test results with predictions from pretrained machine learning models.

**Developed by A. M. Sadek, PhD.**

## Main features

- Import compatible laboratory test reports from Excel.
- Predict cooling capacity, electrical power input, and electrical current using pretrained models.
- Calculate the predicted energy efficiency ratio.
- Compare model predictions with laboratory measurements.
- Display relative deviations and model comparison plots.
- Record analysis results and user comments in a local event log.
- Review previously recorded deviations through the monitoring interface.

## Requirements

The public version has been tested using:

- MATLAB R2025b.
- Windows 11.
- Statistics and Machine Learning Toolbox.

The code dependency analysis identified MATLAB and Statistics and Machine Learning Toolbox. Additional requirements associated with models stored inside MAT-files may depend on their model types.

Other MATLAB releases and operating systems have not been verified. Saved models may require compatible MATLAB and toolbox versions.

This repository contains the MATLAB source application. MATLAB is required to run it.

## Files

Keep these files together in the same folder:

| File | Purpose |
|---|---|
| `ANNS_AC.mlapp` | Main App Designer application |
| `Phi_MLDataFile.mat` | Cooling-capacity prediction models |
| `P_MLDataFile.mat` | Electrical power prediction models |
| `I_MLDataFile.mat` | Electrical current prediction models |
| `AI logo.png` | Interface image |
| `AI-GIF.gif` | Animation displayed during evaluation |

The application automatically locates the prediction models in its own folder.

## Download and start

1. On the GitHub repository page, select **Code → Download ZIP**.
2. Extract the downloaded archive.
3. Open MATLAB.
4. Set MATLAB's **Current Folder** to the extracted folder containing `ANNS_AC.mlapp`.
5. Run:

```matlab
ANNS_AC
```

Alternatively, open `ANNS_AC.mlapp` in App Designer and click **Run**.

## Input data format

The application imports Excel `.xlsx` laboratory reports using a predefined layout.

The importer reads the following ranges from the first worksheet:

| Range | Information |
|---|---|
| `A1:K13` | Product identification and rated information |
| `N15:N33` | Laboratory performance results |
| `N35:N55` | Indoor test conditions and related measurements |
| `N58:N59` | Outdoor temperature conditions |

Values must follow the arrangement expected by the application's `LoadFiles` method. An arbitrary spreadsheet with different row or column positions cannot be imported directly.

## Basic workflow

1. Click **Load Result File** and select a compatible Excel report.
2. Review the imported input parameters and laboratory results.
3. Click **AI Simulator**.
4. Review the predicted values, relative deviations, and comparison plots.
5. Enter a short comment, if needed.
6. Click **Save to Event Logging** to update the comment for the latest recorded analysis.

Use **System Event Logging & Monitoring** to review the current system's event log or import a compatible external Excel logging file.

## Local storage

The application creates its local storage folder at:

```matlab
fullfile(prefdir, 'ANNS_AC')
```

This folder contains:

- `ANNS_EventLogging.mat`: recorded analysis results, comments, and system/user information.
- `ImportedFiles`: local copies of imported laboratory reports.

Email notifications are disabled in the public version.

## Interpretation

Predictions depend on the supplied pretrained models, the input measurements, and the conditions represented during model development.

Displayed deviations and status indicators use the rules implemented in the application. Their interpretation should consider the models' validation results and the laboratory's measurement procedures.

## Troubleshooting

- **A model file is missing:** Keep all three prediction MAT-files beside `ANNS_AC.mlapp`.
- **An image cannot be found:** Retain the supplied image filenames and folder arrangement.
- **Excel import fails:** Check that the report follows the expected laboratory layout.
- **A model class or toolbox is unavailable:** Check the MATLAB release and toolbox requirements of the saved models.
- **The event log is unavailable:** Complete an analysis with **AI Simulator** before opening or updating its event log.

## Feedback

Use the repository's **Issues** tab to report problems.

Include your MATLAB release, reproduction steps, and the complete error message.