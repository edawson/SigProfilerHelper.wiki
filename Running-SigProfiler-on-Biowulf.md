To run SigProfiler on biowulf, you'll need to have a local install associated with the correct python. The following walkthrough should be sufficient for getting up and running on NIH's Biowulf system. A WDL workflow is also described.

### Installing miniconda
The default pip / conda setups on biowulf don't seem to play nicely with user installations anymore, so we're going to install our own conda locally using [the directions on the biowulf user guide](https://hpc.nih.gov/apps/python.html).

```bash
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
mkdir -p /scratch/$USER/temp
TMPDIR=/scratch/$USER/temp bash Miniconda3-latest-Linux-x86_64.sh -p /data/$USER/conda -b
rm Miniconda3-latest-Linux-x86_64.sh

source /data/$USER/conda/etc/profile.d/conda.sh
conda activate base
conda update conda
conda clean --all --yes
```

### Installing SigProfiler
```bash
pip install --user SigProfilerExtractor==1.0.3
pip install --user SigProfilerMatrixGenerator==1.1.5
```

### Install presig
SigProfilerMatrixGenerator used to have a bug that prevented indels in some MAF files from being properly counted. [presig](https://github.com/edawson/presig) solves this and provides robust classification of indels against any reference in FASTA format. presig is a python package and can be installed using pip:

First, install presig's dependencies
```bash
git clone --recursive https://github.com/edawson/presig
cd presig
pip install -r requirements.txt
pip install -e .
```

### Install SigProfilerHelper
SigProfilerHelper is a set of wrapper scripts that allow sigprofiler to run from the command line.
```bash
git clone --recursive https://github.com/edawson/sigprofilerhelper
```

### Install the sigprofiler reference genome
```bash
python sigprofilerhelper/install_reference.py -r GRCh37
```

### installing tidysig
[tidysig](https://github.com/edawson/tidysig) provides a unified plotting interface for SigProfiler outputs. You can install it with `devtools`, however you'll need an interactive session on biowulf to do so, as you cannot run R on the head node.
```bash
sinteractive
# Once in the interactive session...
module load R
git clone --recursive https://github.com/edawson/tidysig
cd tidysig
Rscript scripts/devtools_install.R
cd ..
```

## WDL Wrapper:
After installing all the required packages, you can run the full analysis for both SBS and ID83 contexts using the `sigprofiler_local.wdl` wdl description. You'll need cromwell to do so, and you'll need to modify the `base_inputs.json` parameter description with the paths to your MAF, reference fasta, reference fasta index, and an analysis label.
```
#!/bin/bash
module load python/3.6
module load R
java -jar cromwell-50.jar run -i mod_inputs.json sigprofiler_local.wdl
```

## Individual pipeline stages
The following commands demonstrate the steps needed to produce SBS/ID signatures. These are wrapped inside a WDL script, so there's no longer a need to run them individually - the WDL can perform them all and return the results.

### Generate an SBS matrix
```bash
python sigprofilerhelper/generate_matrix.py -m <MAF file>
```

### Generate an ID matrix with presig
```bash
python presig/presig/presig.py -m <MAF file> -f <FASTA reference genome>
```

### Run SigProfilerExtractor for SBS mutations
```bash
## Test:
python sigprofilerhelper/run_sigprofiler.py -t sigprof_input/output/SBS/PROJECT.SBS96.all -s 1 -e 2 -i 10 -c 4
## Run a real sample, using an appropriate number of iterations
python sigprofilerhelper/run_sigprofiler.py -t sigprof_input/output/SBS/PROJECT.SBS96.all -s 1 -e 8 -i 1000 -c 16
```

### Run SigProfilerExtractor for ID mutations
```bash
## Test:
python sigprofilerhelper/run_sigprofiler.py -t <ID83 TSV file> -s 1 -e 2 -i 10 -c 4
## Run a real sample, using an appropriate number of iterations
python sigprofilerhelper/run_sigprofiler.py -t <ID83 TSV file> -s 1 -e 8 -i 1000 -c 16
```

### Wrapping SigProfilerExtractor in sbatch
```bash
#!/bin/bash

source /data/$USER/conda/etc/profile.d/conda.sh
conda activate base

python sigprofilerhelper/run_sigprofiler.py -t <ID83 TSV file> -s 1 -e 8 -i 1000 -c ${SLURM_CPUS_PER_TASK}
```