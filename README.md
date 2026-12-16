<p align="center">
  <img src="saira/assets/logo.jpeg" alt="SAIRA Logo" width="220">
</p>

<h1 align="center">SAIRA</h1>

<p align="center">
  <strong>Self-consistent Algorithm for spectral Indices measuRements and Analysis</strong>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25297726"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25297726.svg" alt="DOI"></a>
</p>

SAIRA measures spectral indices (equivalent widths and breaks) in 1-D spectra. Before measuring, it
can bring the spectra to a common spectral resolution, correct them for redshift and mask bad pixels,
and it estimates the uncertainties of every index. The results are returned as a `pandas` DataFrame
and saved as a CSV file. Since observed spectra and models can be degraded to the same resolution
before the measurement, the indices of both can be compared directly.

SAIRA is a Python version, with several new features, of PACCE, our Perl code to compute continuum and
equivalent widths ([Riffel & Borges Vale 2011, Ap&SS, 334, 351](https://ui.adsabs.harvard.edu/abs/2011Ap%26SS.334..351R)).
It can be used as a Python library or through a PyQt5 graphical interface.

SAIRA is an initiative of the [SAFFARY group](https://www.if.ufrgs.br/saffary/#tools) (Stellar
Archaeology, Feeding, Feedback, Abundances, and Resolved spectroscopY in AGN), as part of its effort
to provide the community with open source, easy-to-use codes for the analysis of astronomical
spectra.

---

## Installation

We recommend installing SAIRA in its own environment (Conda or `venv`).

### Conda / Mamba

```bash
conda create -n saira_env python=3.12 -y
conda activate saira_env
```

### venv

```bash
python3 -m venv saira_env

# Linux / macOS
source saira_env/bin/activate

# Windows
saira_env\Scripts\activate
```

### Installing SAIRA

From GitHub:

```bash
pip install git+https://github.com/rriffel/saira.git
```

or, to change the code, clone the repository and install it in editable mode:

```bash
git clone https://github.com/rriffel/saira.git
cd saira
pip install -e .
```

SAIRA needs Python 3.10 or newer, `astropy`, `pandas`, `scipy`, `matplotlib` and `PyQt5` (the last
one only for the GUI). They are installed by `pip`.

---

## The GUI

<p align="center">
  <img src="saira/assets/gui_screenshot.png" alt="SAIRA GUI Main Screen" width="900">
</p>

To open the GUI:

```bash
saira-gui          # after pip install
python -m saira    # the same
```

or from Python:

```python
import saira
saira.gui()
```

The window has four sections.

**Step 1 – Input Files (and redshift).** The spectra can be given by a table listing them (it may
also have `sigma`/`FWHM`/`R` columns with the resolution of each spectrum) or by a directory plus a
file extension/pattern, in which case SAIRA finds the files. The redshift correction is in this
section because the way `z` is given depends on this choice. It is off by default. With
**Enable Redshift Correction** checked:

- in **Table / File List** mode each spectrum is corrected with its own redshift, read from the
  table. In this case the table must be a CSV file with `file,redshift` in the header (see
  `examples/sdss_table_example.csv`). The run stops if the column is missing, if the file is not a
  CSV or if a spectrum has no valid redshift;
- in **Auto-discover** mode there is no table, so a single `z` is given and a warning shows that it
  will be applied to *all* spectra in the directory.

**Step 2 – Resolution.** The spectra can be convolved to a common $\sigma$, FWHM or $R$. This is
done after the redshift correction and only when its checkbox is on (it is off by default, and a
`sigma` column in the table does not turn it on). The GUI does not allow convolving to a higher
resolution than the initial one, and it warns if the correction is on but the initial resolution
(from the form or from a `sigma`/`FWHM`/`R` column of the table) or the target resolution is missing.
Every field has a **Value / File** option. With "File" one can give a resolution curve as a function
of wavelength, or one initial resolution per spectrum (the formats are described
[below](#arrays-files-and-values-per-spectrum)). This is useful in directory mode, where there is
no table with these columns.

**Step 3 – Other Settings.** Bad pixels: use a 4th column of the spectra as pixel flags, mask
wavelength regions (rest frame) and set the maximum fraction of bad pixels of an index (see
[Bad pixels](#bad-pixels)). Errors: analytic, with [Vollmann & Eversberg (2006)](https://doi.org/10.1002/asna.2006)
or with first-order propagation of the error spectrum, Monte Carlo, or none. Also: conversion from Å
to magnitudes, negative EWs set to zero and composite indices. The "Select Indices…" button lists all
indices of the `.ind` file with checkboxes. Indices whose limits are outside the wavelength range of
the spectra start unchecked, and checking one of them gives a warning. Using this dialog is optional:
when Run is clicked the same range check is done for all spectra and SAIRA asks before skipping any
index.

**Step 4 – Plots & Output.** Plots of each index, a figure with all indices, and the output
directory.

After a run, the **Plot…** button of the results table opens a plot window. X and Y can be any index
or an expression such as `Mg2 - Fe5270`. "Error bars" uses the `e_<index>` columns, and the figure
can be saved as PNG, PDF or SVG. A second results file can be loaded and plotted over the first one,
e.g. to compare two runs or data and models. The log at the bottom of the window shows the
corrections applied, with their values, and where each file was saved. The setup can be saved and
loaded as a `.json` file.

The setup can also be exported as a Python script. **Export Script (.py)** writes a `run_saira.py`
that calls `saira()` with the same arguments the GUI would use (including the indices chosen in
"Select Indices…"), so the same run can be done on a computer without display. **Load Script (.py)**
does the opposite: it fills the GUI from such a script, or from one written by hand. To do this the
script is executed with a fake `saira()` that only stores its arguments (nothing is measured), so
load only scripts you trust. Anything the GUI cannot show, such as a resolution given as an array in
memory, is listed in a warning.

---

## Using SAIRA as a library

### With a table listing the spectra

```python
from saira import saira

result = saira(
    filename='spectra_list.dat',        # ASCII table with a 'file' column
    path_to_files='./spectra/',         # directory with the spectra
    IndexDefs='Riffel_2019_defs.ind',   # index definitions
    output_file='measurements.csv'      # always written as CSV
)
```

### With a directory

Without a table, SAIRA uses all files in the directory that match the given pattern:

```python
from saira import saira

result = saira(
    path_to_files='./spectra/',
    file_extension='.txt',              # '.txt', '.dat', '*.spec', '*', ...
    IndexDefs='Riffel_2019_defs.ind',
    output_file='measurements.csv',
    do_resolution=True,                 # needed for sigma_ini/sigma_fin to be used
    sigma_ini=180.0,                    # initial sigma, km/s
    sigma_fin=250.0                     # final sigma, km/s
)
```

`result` is a `pandas.DataFrame` with all indices and their errors. The same table is saved in
`output_file` as CSV.

Note that `do_resolution` and `do_redshift` are `False` by default. Without them, `sigma_fin=250.0`
above would not be used, and neither would the `sigma`/`FWHM`/`R`/`z` columns of an input table. See
[Resolution and redshift](#resolution-and-redshift).

### Redshift correction

```python
from saira import saira

result = saira(
    path_to_files='./spectra/',
    file_extension='.txt',
    IndexDefs='Riffel_2019_defs.ind',
    output_file='measurements.csv',
    do_redshift=True,
    z=0.05
)
```

### Removing indices outside the wavelength range of the spectra

The check done by "Select Indices…" in the GUI can also be done in a script:

```python
from saira.saira_wapper import (
    list_spectrum_files, get_spectra_wavelength_range, filter_idx_by_range, write_idx_defs,
)
from saira.SairaFunctions import read_idx_defs
from saira import saira

files = list_spectrum_files(path_to_files='./spectra/', file_extension='.txt')
wave_min, wave_max = get_spectra_wavelength_range('./spectra/', files)

idx_definitions = read_idx_defs('Riffel_2019_defs.ind')
in_range = filter_idx_by_range(idx_definitions, wave_min, wave_max)
print(f"{(~in_range).sum()} of {len(idx_definitions)} indices fall outside "
      f"{wave_min:.1f}-{wave_max:.1f} Å and will be skipped.")

# save the selected indices in a new .ind file...
write_idx_defs(idx_definitions, 'defs_in_range.ind', in_range)
result = saira(path_to_files='./spectra/', file_extension='.txt',
                IndexDefs='defs_in_range.ind', output_file='measurements.csv')

# ...or give the array directly to saira()
result = saira(path_to_files='./spectra/', file_extension='.txt',
                IndexDefs=idx_definitions[in_range], output_file='measurements.csv')
```

---

## From the terminal

### GUI

```bash
saira-gui
# or
python -m saira
```

### Scripts

The examples above can be saved in a `.py` file and run from the terminal:

```bash
cat > run_saira.py << 'EOF'
from saira import saira

result = saira(
    path_to_files='./spectra/',
    file_extension='.txt',
    IndexDefs='Riffel_2019_defs.ind',
    output_file='measurements.csv',
    do_resolution=True,
    sigma_ini=180.0,
    sigma_fin=250.0,
)
print(result.head())
EOF

python run_saira.py
```

If `print_log` is not given, the log goes to the terminal: first a summary of the run setup, then
the progress for each spectrum:

```
Found 12 spectra matching '*.txt' in './spectra/'
============================================================
SAIRA run configuration
============================================================
Resolution correction: True
  sigma_ini=180.0  FWHM_ini=None  R_ini=None
  sigma_fin=250.0  FWHM_fin=None  R_fin=None
Redshift correction: False
Output file: measurements.csv (CSV)
============================================================
----------------------------
Doing file spec_001.txt with error
...
Measurements saved to measurements.csv (CSV)
```

### Log file

To send the log to a file (e.g. when running with `nohup`, `screen` or a job scheduler):

```bash
python -c "
from saira import saira
saira(path_to_files='./spectra/', file_extension='.txt',
      IndexDefs='Riffel_2019_defs.ind', output_file='measurements.csv',
      print_log='saira.log')
"
tail -f saira.log
```

---

## Parameters

| Parameter | Description |
|---|---|
| `filename` | ASCII table with the spectra (`file` column). It may also have `sigma`, `FWHM`, `R` and `z` columns for each spectrum. Not needed if `file_extension` is used. |
| `path_to_files` | Directory with the spectra. Default `'./'`. |
| `file_extension` | Pattern used to find the spectra when there is no `filename` (`'.txt'`, `'.dat'`, `'*.spec'`, `'*'`, ...). |
| `IndexDefs` | Path to an `.ind` file, or the array returned by `read_idx_defs()` (possibly filtered with `filter_idx_by_range()`). |
| `output_file` | Output file, always CSV whatever the extension. Default `'demo.txt'`. |
| `do_resolution` | Default `False`. Must be `True` for any resolution correction, including the table columns. |
| `sigma_ini` / `sigma_fin` | Initial / final velocity dispersion (km/s). Only used with `do_resolution=True`. |
| `FWHM_ini` / `FWHM_fin` | Initial / final FWHM (Å). |
| `R_ini` / `R_fin` | Initial / final resolving power, $R=\lambda/\Delta\lambda$. |
| `do_redshift` | Default `False`. Must be `True` for `z` to be used, including the table column. |
| `z` | Redshift. Only used with `do_redshift=True`. |
| `simulate` | Number of Monte Carlo realizations for the errors. |
| `error` | Analytic errors also for spectra without an error spectrum (noise estimated from the continuum bands). |
| `error_method` | Analytic errors: `'vollmann'` (default, Vollmann & Eversberg 2006) or `'propagation'` (first-order error propagation). |
| `negative_Ew_to_zero` | Set negative EWs to zero. |
| `A_to_mag` | Indices to convert from Å to magnitudes, e.g. `['Mg1', 'Mg2']`. |
| `compute_idx` | Text file with composite indices, one expression per line (e.g. `MgFe'`). |
| `use_flags` | Default `True`. A 4th column of the spectra is read as pixel flags. |
| `mask_regions` | List of `(lambda_min, lambda_max)` intervals, rest frame, masked in all spectra. |
| `bpr_thres` | Maximum fraction of bad pixels in the bands of an index; above it the index is `NaN`. Default `1.0` (no limit). |
| `print_log` | File for the log, instead of the terminal. |
| `path_singleind_plots` | Directory for the plots of each index. |
| `AllIndicesPlot` | File name of the figure with all indices. |
| `allindices_plot_path` | Directory for that figure. |

---

## Resolution and redshift

Both corrections are only applied when `do_resolution=True` and/or `do_redshift=True` (or the
corresponding checkbox in the GUI). Otherwise, `sigma`/`FWHM`/`R`/`z` columns in the input table are
ignored.

The initial and final resolutions can be given in different units, e.g. `FWHM_ini` with
$\sigma_{\text{fin}}$, or $R_{\text{ini}}$ with $\sigma_{\text{fin}}$. Internally all of them are
converted to FWHM in Å as a function of wavelength:

- from $\sigma$ (km/s): $\text{FWHM}(\lambda) = (\sigma \cdot 2.355 / c) \cdot \lambda$
- from $R$: $\text{FWHM}(\lambda) = \lambda / R$

### Arrays, files and values per spectrum

Besides a single number, the resolution parameters and `z` accept:

| What | Parameters | Format |
|---|---|---|
| Resolution as a function of wavelength | `sigma_ini`/`FWHM_ini`/`R_ini` and `sigma_fin`/`FWHM_fin`/`R_fin` | file (or 2-column array) with wavelength (Å) and value. It is linearly interpolated onto each spectrum and kept constant beyond its limits. A 1-D array with one value per pixel is also accepted. |
| One value per spectrum | `sigma_ini`/`FWHM_ini`/`R_ini` and `z` | list/array with one value per spectrum (in the same order as the files), or a file with a `file` column and a `sigma`/`FWHM`/`R`/`z` column (otherwise the 2nd column is used) |

The two kinds of file are distinguished by the first column: numbers for a curve, file names for one
value per spectrum. Only the first two columns of a curve are read, so the E-MILES resolution is
given in two files: `suport_files/e-miles_spectral_resolution_fwhm.dat` (wavelength and FWHM in Å, for
`FWHM_ini`/`FWHM_fin`) and `suport_files/e-miles_spectral_resolution_sigma.dat` (wavelength and
$\sigma$ in km/s, for `sigma_ini`/`sigma_fin`). A curve can be combined with a fixed value, e.g.
`FWHM_ini=<curve>` with `R_fin=1000`. Examples of both kinds of file are included in the package:

```python
from saira import saira

# E-MILES models: FWHM as a function of wavelength (columns: wavelength, FWHM)
models = saira(filename='miles_table.dat', path_to_files='models/', IndexDefs='less_defs.ind',
               do_resolution=True, FWHM_ini='suport_files/e-miles_spectral_resolution_fwhm.dat',
               sigma_fin=300.)

# SDSS spectra found by extension: sigma and z for each spectrum (columns: file, sigma, z)
data = saira(path_to_files='sdss_example/', file_extension='.txt', IndexDefs='less_defs.ind',
             do_resolution=True, sigma_ini='examples/sdss_table_example.dat', sigma_fin=300.,
             do_redshift=True, z='examples/sdss_table_example.dat')
```

Columns of the input table (`sigma`, `FWHM`, `R`, `z`) take precedence over these parameters. If more
than one initial (or final) resolution is given, $\sigma$ is used before $R$, and $R$ before FWHM. The
wavelengths of a curve refer to the spectrum *after* the redshift correction.

A convolution can only make the resolution worse. If the final resolution is higher than the initial
one, SAIRA raises a `ValueError` (a dialog in the GUI). The same happens if `do_resolution` is on
without an initial and a final value, or if `do_redshift` is on without any `z`.

Every run starts by printing a summary of the setup (to the terminal, the log file or the GUI log):

```
============================================================
SAIRA run configuration
============================================================
Resolution correction: True
  sigma_ini=180.0  FWHM_ini=None  R_ini=None
  sigma_fin=250.0  FWHM_fin=None  R_fin=None
Redshift correction: False
Output file: measurements.csv (CSV)
============================================================
```

---

## Index definitions file

The file has four columns separated by `|`:

```
# Name     Line                    RedCont                BlueCont                Ref.
Mgb  |  5160.1250-5192.6250  |  5142.6250-5161.3750, 5191.3750-5206.3750  |  (Trager+98)
```

These are the name, the wavelength limits of the line (equal limits for a break), the continuum
bands as comma-separated pairs, and the reference. Two definition files are included in
`saira/suport_files/`: `Riffel_2019_defs.ind` and `less_defs.ind`.

When indices from different spectral regions are used together (e.g. optical and near-IR), some of
them may be outside the wavelength range of a spectrum. These indices can be removed before the run,
in a script (see [Removing indices outside the wavelength range of the spectra](#removing-indices-outside-the-wavelength-range-of-the-spectra))
or with "Select Indices…" in the GUI.

---

## Bad pixels

Bad pixels are handled by replacing them with a linear interpolation of the good pixels (for the
error spectrum the variance is interpolated) and by setting an index to `NaN` when the fraction of
bad pixels in its bands (the *bad pixel ratio*) is larger than `bpr_thres`. An index with no good
pixel in the central band is never measured. A pixel is bad when:

- the spectrum file has a **4th column** and its value is not zero (`use_flags=True`, the default);
- it is inside one of the `mask_regions`, a list of `(lambda_min, lambda_max)` intervals in the
  **rest frame**, applied to all spectra (e.g. emission lines or sky residuals);
- its flux is not finite, or its error is not finite or not positive (unless all errors are zero or
  negative, which means there is no error spectrum).

```python
result = saira(filename='spectra.csv', path_to_files='./spectra/', IndexDefs='less_defs.ind',
               do_redshift=True,
               mask_regions=[(4855, 4870), (5570, 5585)],   # e.g. Hbeta emission and a sky line
               bpr_thres=0.3)                               # NaN if more than 30% bad pixels
```

`eqw()` accepts the same `mask` (boolean array, `True` = bad), `mask_regions` and `bpr_thres`
arguments, and `bad_pixels()` returns the mask of a spectrum.

## Errors

SAIRA has three ways to estimate the errors:

1. **Analytic, Vollmann & Eversberg** (`error_method='vollmann'`, default). It uses the S/N of the
   mean flux in the central band and equation (7) of
   [Vollmann & Eversberg (2006)](https://doi.org/10.1002/asna.2006), Astronomische Nachrichten
   ([arXiv](https://arxiv.org/pdf/astro-ph/0606341.pdf)). It is fast, but it does not include the
   noise of the continuum bands and the depth of the feature enters only approximately. For the SDSS
   examples it agrees with Monte Carlo within ~2% on average, with a scatter of ~±15%.
2. **Analytic, error propagation** (`error_method='propagation'`). The error of each pixel is
   propagated, to first order, through the same operations used to measure the index (interpolated
   band edges, mean flux of the continuum bands, least-squares pseudo-continuum and trapezoidal
   integration), assuming uncorrelated pixel errors: σ² = Σᵢ (∂I/∂Fᵢ)² σᵢ². It includes the noise of
   the continuum bands and the depth of the feature, and agrees with Monte Carlo within a few per cent
   (`index_error()` in `SairaFunctions.py`).

When there is no error spectrum (`error=True`), both analytic methods estimate the noise per pixel
from the RMS around a linear fit to the continuum band(s). This is only an approximation.

3. **Monte Carlo** (`simulate=N`). `N` spectra are generated from the flux and error arrays, the
   indices are measured in each of them, and the error is their standard deviation.

---

## Convolution

The convolution uses a Gaussian kernel with sigma varying with wavelength, computed in Fourier space
as in [Cappellari (2022)](https://ui.adsabs.harvard.edu/abs/2022arXiv220814974C). The error spectrum
is propagated following [Klein (2021)](https://ui.adsabs.harvard.edu/abs/2021RNAAS...5...39K). This
allows the use of a resolution that changes with wavelength, instead of a single sigma for the whole
spectrum.

---

## Examples

Two notebooks are included:

- **`Examples.ipynb`**: measuring indices, convolution to a common resolution, conversion to
  magnitudes, composite indices, Monte Carlo errors and plots.
- **`Models_and_obs.ipynb`**: indices of SDSS spectra and E-MILES models at the same resolution, and
  ages and metallicities from interpolation in the model grid.

---

## Citation

If you use SAIRA, please cite the SAIRA paper:

> Riffel, R. & Benedetti, J. P. V., SAIRA: a Self-consistent Algorithm for spectral Indices
> measuRements and Analysis, Ap&SS (submitted)

the software (version 1.0.0):

> Riffel, R. & Benedetti, J. P. V., 2026, SAIRA v1.0.0, Zenodo, doi:10.5281/zenodo.25297727

(doi:10.5281/zenodo.25297726 always points to the latest version)

and the PACCE paper, on which SAIRA is based:

> Riffel, R. & Borges Vale, T., 2011, Ap&SS, 334, 351, doi:10.1007/s10509-011-0731-9

---

## License

SAIRA is distributed under the MIT License (see [LICENSE](LICENSE)).
