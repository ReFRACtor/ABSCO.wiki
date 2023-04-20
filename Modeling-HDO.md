Heavy water (HDO) is a special case in the absorption coefficient (_k_ or ABSCO) computation. The required steps are listed below:

1. providing an HDO profile for the pressure levels that are to be modeled
2. running LBLRTM with HDO/isotopologue 162 spectroscopy, which is provided in the [AER Line File Releases](https://zenodo.org/record/5498272) along with the ASCII line parameters for full water vapor and other isotopologues.
3. disabling the water vapor self and foreign continua
4. using water vapor VMRs in the LBLRTM `TAPE5` and producing layer amounts -- _n<sub>WV</sub>_ -- in the resulting `TAPE7`
5. calculating _k_ by dividing optical depths by the **HDO** layer amounts -- _n<sub>HDO</sub>_ = _n<sub>WV</sub>_ * _n<sub>HDO/WV</sub>_

where _n<sub>HDO/WV</sub>_ is the fraction of HDO in water vapor.

Some low-level details for modeling HDO in the ABSCO code are provided in #17, but the necessary, distilled details are in this Wiki page. We'll elaborate on items 1 and 2 in the sections that follow.

**When generating an HDO-only ABSCO file, Step 2 requires a change to the `.ini` configuration file compared to other species.** Specifically, the `tape1_path` option must be set to the `01_h2o_162_only` line file, and not one of the files containing primary H2O lines. Neglecting to change this will cause lines for all isotopologues to be used instead of just HDO, producing absorption coefficients that are too large.

# HDO Profile

Currently, we have run ABSCO with a US Standard Atmosphere and the "standard" fraction of HDO to H2O (_n<sub>HDO/WV</sub>_). The [code](https://github.com/ReFRACtor/ABSCO/blob/master/VMR/standard_atm_HDO_profile.py) to do this is in version control along with the [HDO standard atmosphere profile](https://github.com/ReFRACtor/ABSCO/blob/master/VMR/HDO_example_profile.csv) in CSV form. The latter was generated with the former with:

```
standard_atm_HDO_profile.py
```

in the `VMR` subdirectory. By default, the standard HDO ratio of 3.107e-4 is applied to water vapor amounts at each pressure level provided by [`USS_AIRS_profile.csv`](https://github.com/ReFRACtor/ABSCO/blob/master/VMR/USS_AIRS_profile.csv), and the corresponding CSV is written to the aforementioned `HDO_example_profile.csv`.

For non-standard HDO ratios, users can apply the ratio with the `--hdo-scale` keyword argument into `standard_atm_HDO_profile.py`:

```
standard_atm_HDO_profile.py -s 3.4177e-4
```

where the scaling factor of 3.4177e-4 (10% augmentation of the standard ratio) is applied to all pressure levels. Again, the output file is written to `HDO_example_profile.csv`, which can be altered with the `--out-csv` keyword.

If the HDO relative fraction is not constant, users will have to generate a CSV that resembles `HDO_example_profile.csv` and contains the HDO VMR (ppmv).

Whatever the user specifies for the HDO profile path -- again, `HDO_example_profile.csv` by default -- will be used in the `hdofile` field of the input [configuration file](https://github.com/ReFRACtor/ABSCO#setup-configuration-file-). Profiles provided in the `vmrfile` and `hdofile` fields must be consistent in the number of pressure levels. Note that using different HDO amounts leads to very slightly different _k_ values, since differences in the number of molecules lead to different self and foreign widths and therefore different line shapes. This is of course true for any species with different self and foreign parameters. 

# HDO ASCII Line File

Including  only HDO (or isotopologue 162) line parameters in the ASCII line file is the simplest way to obtain HDO optical depths from LBLRTM. Fortunately, the full water vapor line file can be broken up into separate iso files for each of its constituent isotopologues, so users do not have to build this file themselves. However, these parsed iso line files were not provided in the AER Line File releases after v3.7 and before 3.8.2, so end users are urged to [download a release](https://zenodo.org/record/5498272) with these constituent line files. In that release, there are three variants of the line files:

1. The main `aer_v_x.y.z` file in the `line_file` directory of the release, which contains lines for all species and all isotopologues.
2. Per-species files, e.g. `01_H2O`, in each of the sub-directories under the `line_files_By_Molecule` directory of the release. These files contain lines for all isotopologues of that specie.
3. Per-isotopologue files, e.g. `01_h2o_161_only`, in the same directories as the per-species files. These files contain lines for a single isotopologue.

Once users have the v3.8.2 or later files locally, they can use the paths to to one of the per-isotopologue files, e.g. `01_h2o_162_only` (only HDO lines) or `01_h2o_161_only` (only the main H2O isotopologue), as they would with the full water vapor line file (i.e., in the `tape1_path` of the aforementioned configuration file). If the HDO ABSCO coefficients or optical depths simulated using them are too large, confirm that the `.ini` configuration file for the HDO table uses the **162_only** line file as the `tape1_file`.

For future line file releases, AER developers can generate constituent iso line files following the guidance in https://github.com/ReFRACtor/ABSCO/issues/17#issuecomment-1405197949.