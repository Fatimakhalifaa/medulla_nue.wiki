# **Set up the Dependencies**

```
# sl7
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh

# For ICARUS:
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh

# Set up the required dependencies
setup sbnana v10_01_02_01 -q e26:prof

# Get a token
htgettoken -a htvaultprod.fnal.gov  -i icarus

# To open a shell where the token is created and renewed automatically
httokensh -a htvaultprod.fnal.gov -i icarus -- /bin/bash

# To build
setup cmake v3_27_4
cmake .. && make -j4
```

# **Running the Selection**
### Running Medulla in GPVM
From the build directory
```
./selection/medulla /exp/icarus/data/users/fatima/medulla_nue/selection/toml/nue_cvext.toml
```

### Running Medulla in the grid

1. Create a project (outside sl7)
```
python3 batch/medulla.py -t /exp/icarus/data/users/fatima/medulla_nue/selection/toml/nue_cvext.toml -p /pnfs/icarus/scratch/users/faabdalr/medulla/nue/nue_cvext -b 10 --create-project
```

2. Submit a test  (outside sl7)
```
python3 batch/medulla.py -p /pnfs/icarus/scratch/users/faabdalr/medulla/nue/nue_cvext -e icarus --test-job --branch feature/nue_analysis --memory 12000 --disk 30
```

3. Verify the test output 
```
#Open the ROOT file and check for TTrees with entries:
# spack env
. /cvmfs/larsoft.opensciencegrid.org/spack-v0.22.0-fermi/setup-env.sh

# root
spack load /hljl7gy

# Open the root file and check for TTrees with entries
ls -lh /pnfs/icarus/scratch/users/faabdalr/nueCC_inclusive_all_ntest/output/
root -l /pnfs/icarus/scratch/users/faabdalr/medulla/nue/nue_cvext/output/output_jobid0000.root

# Inside root:
_file0->ls()
events->cd("cvext")
selected->GetEntries()
```
> [!NOTE]
> If the jobs finished but there are no output files, you probably forgot to push and commit your changes.

4. If everything looks good submit all jobs  (outside sl7)
```
python3 batch/medulla.py -p /pnfs/icarus/scratch/users/faabdalr/medulla/nue/nue_cvext -e icarus --launch-jobs --branch feature/nue_analysis --memory 12000 --disk 30 
```

5. Merge the output files
```
hadd /exp/icarus/data/users/fatima/medulla_output/nue/selection/nue_cvext.root /pnfs/icarus/scratch/users/faabdalr/medulla/nue/nue_cvext/output_jobid*.root
```
# **POT Correction**
SPINE fails on some spills, but the CAF keeps their POT, so the MC exposure is overestimated and the prediction comes out too low by the failed fraction. 
These steps correct the POT and livetime of each MC sample in the Medulla output file. Run them from the
``` 
/exp/icarus/data/users/fatima/POT_fix 
```

#### 1. Count failed spills (once per sample)

**All samples:** the sample list (`<name> <glob>` per line) is inside `run_pot_all.sh`. To add a sample, add a line there. Then run:

```
nohup ./run_pot_all.sh > run_pot_all.log 2>&1 &
```

**A single sample** (keep the quotes around `name=glob`):

```bash
# spack env 
. /cvmfs/larsoft.opensciencegrid.org/spack-v0.22.0-fermi/setup-env.sh
spack load /hljl7gy

mkdir -p pot_out

nohup python3 -u pot_check.py --max-files 0 --workers 8 --add "<name>=<glob>" \
    --out pot_out/<name> --cache pot_out/cache_<name>.json > pot_out/log_<name>.txt 2>&1 &

# Example
nohup python3 -u pot_check.py --max-files 0 --workers 8 --add "CVEXT=/pnfs/icarus/persistent/users/dcarber/spine/NuMI_CV_ext/v09_89_01_02p02_redo/*.root" \
    --out pot_out/CVEXT --cache pot_out/cache_CVEXT.json > pot_out/log_CVEXT.txt 2>&1 &
```

**Progress:**
```bash
tail -f run_pot_all.log                  # all samples: "finished <name> (exit 0)" per sample, then "ALL DONE"
tail -f pot_out/log_<name>.txt           # one sample: "N files (M to read)", then "50/M", "100/M", ...
pgrep -af pot_check.py                   # samples still running
ls pot_out/*_summary.json | wc -l        # summaries written so far
grep -l "\[fail\]" pot_out/log_*.txt     # samples with unreadable files
```
When it finishes, check that `unreadable` is 0 in `pot_out/<name>_summary.json`.

#### 2. Map file

One line per directory under `events/`, giving the directory and the sample name in `pot_out/`:

- All samples in a file: `pot_map_nue.txt`
- A single sample: `echo "G4_CV  G4_CV" > pot_map_single.txt`

#### 3. Dry run, then apply (`apply_pot.py`) on the medulla output file

```bash
cp <file>.root <file>_uncorrected.root                                          # backup
python3 apply_pot.py <file>.root --map <map>.txt --summaries pot_out            # dry run: check factors and directories 

# If it didn't say "already scaled", apply the correction
python3 apply_pot.py <file>.root --map <map>.txt --summaries pot_out --apply    # write
```
Use the full map to correct every sample in the file, or the one-line map for a single sample. The script prints one line per directory as it goes.

#### 4. Verify and record
```bash
python3 apply_pot.py <file>.root --map <map>.txt --summaries pot_out   # every directory should say "already scaled"
python3 pot_table.py pot_out pot_corrections.txt                      # old POT, scale, corrected POT per sample
```

> [!NOTE]
> Apply the correction once. The `pot_scaled` marker prevents a second application, and `pot_scale = 1.0` stays in to_gundam.
>
> CVEXT and Detector variations are corrected before `run_systematics`. 
>
> Data and off-beam are not corrected, because the test needs MC truth.

# **Run Systematics**
## 1. Cross-section & detector systematics
### Run xsec systematics with the selection
Systematic weights can be added to the job output by adding an additional option to the tree block in the selection configuration file

```
[[tree]]
name = "selected"
sim_only = false
add_systematics = true
add_exposure = true
mode = "reco"
cut = [
    ...
]
branch = [
    ...
]
```
Trees with add_systematics = true will have additional trees created in the output file corresponding to the configured systematics. This configuration is provided with the sys_template.toml file in the medulla/batch directory. Only samples marked as ismc = true will have systematics applied.

### Run xsec & detector systematics on the selection output (after POT correction)
1. Run the selection for the CV and all the detector samples and merge them (with add_systematics = false).
2. Run systematics on the merged file (nue_all_noG4.root), run_systematics is the C++ binary built from systematics/. It takes exactly one argument, a TOML config: systematics/toml/NuMI_nue_CV_ext.toml.

#### Systematics TOML: cross section (GENIE multisim/multisigma) and detector systematics

* Input path should point to the MC sample you made via medulla (nue_all_noG4.root).
* Weights path should point to the flat root files that contain the cross section and detector systematics.
* Then in the toml file you will need to specify which trees you want to have the systematics added to or just copied over to the output file.
* Output: icarus_numi_nue_mc_signal_ext_sys.root, written under events/cvext/.
```
[input]
path = '/exp/icarus/data/users/fatima/medulla_output/nue/selection/nue_all_noG4.root'
weights = '/pnfs/icarus/persistent/users/dcarber/spine/NuMI_CV_ext/v09_89_01_02p02_redo/*.flat.root'

use_additional_hash = true

[output]
path = '/exp/icarus/data/users/fatima/Medulla_output/nue/systematics/nue_xsec_det_sys.root'
histogram_destination = 'variations/'

[[sysvar]]
name = 'reco_leading_electron_p'
bins = [30, 0, 3000]

[variations]
keys = [ 'cv_nue', 'var01p','var01m', 'var02m','var02p', 'var03m', 'var03p','var04m','var04p','var05','var06','var07','var08','var09']
origin = 'events/'
tree = 'selected'
result_destination = 'detsys_results/'
variable = 'reco_leading_electron_p' 
bins = [30, 0, 3000]
nuniverses = 1000
variable_length = false

[[tree]]
origin = 'events/cvext/selected'
destination = 'events/cvext/'
name = 'selected'
action = 'add_weights'
table_types = ['multisim', 'multisigma', 'variation']

[[tree]]
origin = 'events/cvext/signal'
destination = 'events/cvext/'
name = 'signal'
action = 'add_weights'
table_types = ['multisim', 'multisigma', 'variation']

[[tree]]
origin = 'events/data/selected'
destination = 'events/data/'
name = 'selected'
action = 'copy'

[[tree]]
origin = 'events/offbeam/selected'
destination = 'events/offbeam/'
name = 'selected'
action = 'copy'
...
```

Then run systematics:
```
./build/systematics/run_systematics systematics/toml/NuMI_nue_CV_ext.toml
```

## 2. GEANT4 Systematics
For the Geant4 systematics this will need to be done with seperate toml file since they will need to be run on the Nue+numu CV detector varation files. 

#### Systematics TOML: Geant4 systematics
* Input path should point to the MC sample you made via medulla (nue_G4.root).
* Weights path should point to the flat root files that contain the G4 weights.
* Then in the toml file you will need to specify which trees you want to have the systematics added to.
* Output: nue_G4_sys_pi.root, written under events/G4/.

```
[input]
path = '/exp/icarus/data/users/fatima/medulla_output/nue/selection/nue_G4.root'
weights = '/pnfs/icarus/persistent/users/kyjung/G4Reweight/NuMI/icaruspro_production_v09_89_01_02p02_2025A_NuMI_nuCos_CV_detsys_nu_cos_CV_scrub/*.flat.root'

use_additional_hash = true

[output]
path = '/exp/icarus/data/users/fatima/Medulla_output/nue/systematics/nue_G4_sys_pi.root'
histogram_destination = 'variations/'

[[sysvar]]
name = 'reco_leading_pion_p'
bins = [30, 0, 3000]

[[tree]]
origin = 'events/G4_CV/selected'
destination = 'events/G4/'
name = 'selected'
action = 'add_weights'
table_types = ['multisigma','multisim','variation']

[[tree]]
origin = 'events/G4_CV/signal'
destination = 'events/G4/'
name = 'signal'
action = 'add_weights'
table_types = ['multisigma','multisim','variation']

...
```

#### Merge the outputs from (1) and (2)
```
hadd -f /exp/icarus/data/users/fatima/Medulla_output/nue/systematics/nue_ext_det_G4_sys.root nue_ext_det.root nue_G4_sys_pi.root
```
At this point the merged file has cross section, detector, and Geant4 systematics.

## 3. Flux Systematics
Flux systematics (ppfx central-value reweighting, beam-focusing uncertainties, hadron production / PCA components) aren't produced by run_systematics — they come from a separate script outside this repo.
```
NuMI_flux_input.py
```
It opens the merged root file in place and adds weights for one tree under events/cvext/. Edit these variables at the top of the script before running:
* file_name (line 16) — path to the merged root file to add flux weights to
* file_flux (line 19) — path to the external NuMI flux-uncertainty file (g4numi reweights, beam-focusing uncertainties, ppfx weights, PCA components)
* horn_current (line 17) — 'fhc' or 'rhc'
* tree_name (line 26) — which tree under events/cvext/ to add flux weights to.
* You will also need it to point to the NuMI flux input file: 2025-04-08_out_450.37_7991.98_79512.66.root

What it produces:

A new tree, {tree_name}_NuMIfluxsimTree, written under events/cvext/ in the same file. It holds 28 flux systematic branches — beam-focusing (hysyst_beam_*, 7-point sigma each) and hadron-production PCA components (hysyst_hpc_*) — looked up per event from the flux file's histograms using the event's true neutrino energy and flavor.
Separately, it also writes ppfx_cv_weight directly onto the events/cvext/{tree_name} event tree itself, as its own ordinary branch — not inside the _NuMIfluxsimTree. This is the central-value ppfx flux reweight, added as a plain branch on the event tree because some downstream tools (e.g. CalcXsec.ipynb) read weights straight off the event tree rather than from a systematics tree. If ppfx_cv_weight already exists on that tree, the script prints a warning and leaves it alone rather than duplicating it — re-run against a fresh copy of the file if you need to regenerate it.

After this step, the merged file has cross section, detector, Geant4, and flux systematics.
```
/exp/icarus/data/users/fatima/Medulla_output/Systematics/pre_gundam/nue_all_sys.root
```

